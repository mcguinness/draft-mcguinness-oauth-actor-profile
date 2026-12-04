---
title: "OAuth Actor Profile for Delegation"
abbrev: "OAuth Actor Profile"
category: std
docname: draft-mcguinness-oauth-actor-profile-latest
submissiontype: IETF
number:
ipr: "trust200902"
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - oauth
 - delegation
 - actor
 - token exchange
 - token
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "mcguinness/draft-mcguinness-oauth-actor-profile"
  latest: "https://mcguinness.github.io/draft-mcguinness-oauth-actor-profile/draft-mcguinness-oauth-actor-profile.html"

author:
 -
    fullname: Karl McGuinness
    organization: Independent
    email: public@karlmcguinness.com

normative:
  RFC6749:
  RFC6750:
  RFC7009:
  RFC7519:
  RFC7521:
  RFC7523:
  RFC7800:
  RFC8705:
  RFC7662:
  RFC8414:
  RFC9728:
  RFC8693:
  RFC9068:
  RFC8725:
  RFC9449:
  I-D.ietf-oauth-identity-assertion-authz-grant:
    title: "Identity Assertion JWT Authorization Grant"
    author:
     -
        fullname: Aaron Parecki
        organization: Okta
     -
        fullname: Karl McGuinness
        organization: Independent
     -
        fullname: Brian Campbell
        organization: Ping Identity
    date: 2026-10-31
    seriesinfo:
      Internet-Draft: draft-ietf-oauth-identity-assertion-authz-grant-06
    target: https://www.ietf.org/archive/id/draft-ietf-oauth-identity-assertion-authz-grant-06.txt
  OpenID.Core:
    title: "OpenID Connect Core 1.0"
    author:
      org: OpenID Foundation
    date: 2014-11-08
    target: https://openid.net/specs/openid-connect-core-1_0.html
  I-D.mora-oauth-entity-profiles:
    title: "OAuth Entity Profiles"
    author:
     -
        fullname: Sreyantha Chary Mora
        organization: Microsoft
     -
        fullname: Pamela Dingle
        organization: Microsoft
     -
        fullname: Karl McGuinness
        organization: Independent
    date: 2026-10-16
    seriesinfo:
      Internet-Draft: draft-mora-oauth-entity-profiles-02
    target: https://www.ietf.org/archive/id/draft-mora-oauth-entity-profiles-02.txt
  I-D.parecki-oauth-jwt-dpop-grant:
    title: "OAuth 2.0 JWT Authorization Grant with DPoP Binding"
    author:
     -
        fullname: Aaron Parecki
        organization: Okta
    date: 2026-10-30
    seriesinfo:
      Internet-Draft: draft-parecki-oauth-jwt-dpop-grant-02
    target: https://www.ietf.org/archive/id/draft-parecki-oauth-jwt-dpop-grant-02.txt


...

--- abstract

This document profiles the OAuth Token Exchange actor claim for delegated access. It specifies how an authorization server identifies the actor, verifies delegation, and carries the actor chain across token exchange, JWT assertion grants, and refresh. It also specifies how a resource server verifies the presenter and authorizes the actor to exercise the subject's authority.

--- middle

# Introduction

A user authorizes a reporting service to read invoices. The access token identifies the user in `sub` and the reporting service in `act`. The invoices API needs both identities. The user must have access to the invoices, and the reporting service must have permission to read them for that user. A client registration alone does not establish that relationship.

{{Section 4.1 of RFC8693}} defines the `act` claim and its nesting. This profile specifies which namespace identifies each actor, what evidence permits an issuer to add an actor, and what happens when another grant carries the same delegation forward. An issuer can issue a JWT access token {{RFC9068}} or a JWT authorization grant {{RFC7523}}. An RS can obtain equivalent claims by introspection {{RFC7662}}. The companion [OAuth Actor Profile for Transaction Tokens and Workload Credentials](https://mcguinness.github.io/draft-mcguinness-oauth-actor-profile/draft-mcguinness-oauth-actor-transaction-tokens.html) specifies how a workload participates in a transaction.

## Conventions and applicability {#applicability}

{::boilerplate bcp14-tagged}

This document uses the terminology of {{RFC6749}} and {{RFC8693}}. AS means authorization server. RS means resource server. The *subject* is the principal whose authority is exercised. The *current actor* exercises it. The *presenter* is the intended holder of the token. For a delegated token, the current actor is its presenter. The OAuth client requesting the token can be a different party.

The AS applies this profile when the grant profile or resource requires it, or when its configuration selects it for the request. It makes this determination before validating the inputs. Neither a token's shape nor the AS's advertisement of support selects the profile. Other requests follow the applicable OAuth specifications. An AS MUST enforce a resource's delegation requirement across the grant types it accepts.

# Identifying the actor {#actor-profile}

A token representing delegation MUST carry an `act` object. On a non-delegated issuance, the issuer MUST omit `act`. Differences between `sub` and `client_id` do not establish delegation. The `client_id` and `azp` claims retain their client-identity meanings.

## Actor object {#actor-object-structure}

Each `act` object has the following members:

| Member | Meaning |
|---|---|
| `iss` | REQUIRED. A StringOrURI {{RFC7519}} identifying the namespace that assigned or asserts the actor identifier. |
| `sub` | REQUIRED. A StringOrURI identifying one actor in that namespace. |
| `act` | OPTIONAL. An actor object identifying the immediately preceding actor. |
| `sub_profile` | OPTIONAL. Entity classification of this actor under {{I-D.mora-oauth-entity-profiles}}. |

Together, (`act.iss`, `act.sub`) identify the actor. The token issuer vouches for that pair. The namespace in `act.iss` need not be the token issuer and does not identify who signed an earlier hop. An actor object is conforming only if every nested actor object conforms. A recipient MUST reject a nonconforming chain where the profile applies. An RFC 8693 actor without `iss` can be processed under other rules on another path. An issuer MUST NOT fill in its missing namespace or import it into a conforming output.

Extension member names follow {{Section 4 of RFC7519}}. A recipient ignores members whose semantics it does not implement. Unknown members still travel with an inherited chain. When an issuer carries a chain unchanged, its parsed JSON value MUST equal the original, including nested objects and unknown members. Whitespace and object member order can differ.

The top-level `sub_profile` classifies the subject. An issuer assigning a new actor's class obtains it from the validated credential, registration, or policy for that pair. An implementation using classification validates its syntax and applies its allowed values to the subject and current actor. A carried, syntactically valid classification retains unrecognized values. A resource requiring a particular class MUST establish it from a trusted issuer.

## Comparing identities {#identifier-reconciliation}

Compare actor pairs by their exact issuer and subject values. Identifiers in different claims or namespaces identify the same entity only when a configured mapping establishes equivalence in the validated tenant context. A completed check that cannot establish a required match fails. A temporary mapping-service failure that prevents a decision is a server error.

An actor derived from a client registration has the client's `client_id` as `act.sub` and the registering AS's issuer identifier as `act.iss`. When client identifiers are tenant-local, the AS MUST use the tenant's client namespace as `act.iss`. If it cannot derive a unique pair it MUST reject with `actor_unauthorized`. The pair derived from that registration identifies that client for identity comparisons.

For an externally issued actor credential with a tenant-local subject, the AS needs a trusted mapping to a pair unique across that issuer's tenants. Absence of that mapping is an invalid input.

An issuer or RS MUST reject a delegated token whose outermost actor pair equals the token's (`iss`, `sub`), or whose current actor and subject are the same entity under a configured mapping. When establishing a new actor, compare it with the input subject in the namespace where the pair is unique, using any validated tenant context. Check the final output again after any subject translation. When assigning a new outermost pair would give distinct entities identical pairs in the output, use the appropriate tenant-specific client namespace or reject with `actor_unauthorized`. If an inherited outermost actor would identify the output subject, the chain cannot be carried unchanged. Reject with the grant's [input-validation error](#actor-profile-error-responses), including `invalid_grant` for a recorded chain on refresh.

A recipient that relies on equivalence between a translated subject and an upstream subject MUST establish that equivalence through a trusted mapping, an applicable trust agreement, or independently verifiable evidence.

# Issuing delegated tokens {#delegation-chains}

The AS first validates the inputs under the applicable grant and credential profiles. It establishes the subject, current actor, and presenter as specified for the grant below. It then determines the output chain, binding, and authority. [Token endpoint errors](#actor-profile-error-responses) gives the rejection codes.

## Accepting a chain {#validate-inbound-chain}

On a request subject to this profile, the issuer MUST reject a subject token or assertion grant carrying `act` as an invalid input if no implemented credential profile applies to it. A token-type URI alone does not select a credential profile. The issuer validates the carrier token under the applicable profile and MUST establish that it trusts the issuer of that token to assert the outermost actor pair.

For a chain recorded with a refresh grant, validate the refresh token and use the recorded state. [Refresh](#delegated-token-issuance) specifies which checks on that state are optional, both on refresh and on Token Exchange with a refresh token. Extending the chain remains subject to the output depth limits.

Each `act` object is one hop. An implementation MUST enforce a local maximum on visible hops. The minimum supported depth is one. On a path configured to extend chains, an issuer MUST NOT reject an otherwise permitted extension from one visible hop to two solely because of its visible-depth limit. The same rule applies to a recipient configured to accept nested chains when it receives an otherwise valid two-hop chain. Cross-domain multi-hop implementations SHOULD support at least four.

Nested actors are informational under {{Section 4.1 of RFC8693}}. Recipients can check their structure and retain them for audit. They MUST NOT use them to authorize access or determine scope. The carrier's signature supplies no independent proof from prior actors or issuers.

## Determining the output chain {#determine-output-chain}

An independent delegation basis authorizes a particular actor to act for the subject. Examples include a grant, a consent record, a policy for the pair, and a trusted `may_act` as specified below. Authenticating an actor does not by itself supply this authorization.

When the AS adds an actor from an `actor_token`, the issuing AS vouches for that actor. The output alone does not establish that the subject-token issuer identified or authorized the added actor.

The AS MUST use the first applicable row:

| Request | Delegation check | Issued chain |
|---|---|---|
| Establishes an actor whose pair exactly equals the inbound outermost pair | Confirm authorization for the pair of subject and actor | Preserve the inbound chain unchanged |
| Establishes any other actor | Confirm authorization for the pair of subject and actor | Place the new actor outside the entire inbound chain, if any |
| Establishes no new actor and has a validated chain | The AS SHOULD evaluate the preserved relationship | Preserve the inbound chain unchanged |
| Establishes no actor and has no chain | None | Omit `act` |

A match established only by mapping takes the second row. If the request establishes an actor that identifies the subject, the AS MUST reject it as an invalid input. It cannot turn the request into a non-delegated issuance. If the relationship is prohibited or a required authorization check concludes without confirming it, the AS MUST reject with `actor_unauthorized`. The refresh exception appears in [Refresh](#delegated-token-issuance).

The issuer MUST preserve every inherited actor and member unless [Omission and completeness](#omit-prior-actors) permits omission. If the required chain cannot be issued, reject the request. Reject with `invalid_request` if adding a hop would exceed the visible-depth limit. When total depth is limited, the evidence must cover the resulting chain, including every hidden actor and the new hop. If it cannot establish that the result fits, reject with `invalid_request`. Re-establishing the exact same actor adds no hop.

## Subject and authority of the output {#common-issuance}

Across all grants the issuer MUST preserve the subject's identity and keep the issued authority within the grant. A JWT access token follows {{RFC9068}}. Its `client_id` identifies the requesting OAuth client. A JWT authorization grant follows [JWT assertion grants](#jwt-assertion-grants).

For either output, reject with `invalid_scope` if no scope remains after scope reduction and before actor restrictions. If the actor is categorically unauthorized for the remaining scope, reject with `actor_unauthorized`. If an actor's scope ceiling excludes all requested values, reject with `invalid_scope`. A temporary failure that prevents evaluation is a server error. When the granted scope differs from the requested scope, return the granted `scope` in the token response ({{Section 5.1 of RFC6749}} and {{Section 2.2.1 of RFC8693}}).

## Omission and completeness {#omit-prior-actors}

By default an issuer preserves the full inherited chain or rejects the request. An issuer MAY omit inner actors only under a profile or trust agreement binding every relying party, including recipients of derived tokens. The agreement defines a detectable marking, its propagation, and the processing of incomplete chains. Before omission, the issuer MUST apply the input and output checks, including depth limits. It removes only whole inner actors, preserves the order and other members of retained actors, retains the outermost actor, and marks the issued token. Each issuer deriving a token from a marked chain carries the marking forward as the agreement specifies. An issuer that knows its input is incomplete MUST reject unless the agreement covers its output. Refresh never removes actors.

A recipient requiring a complete chain MUST reject unless a trusted positive assertion or an applicable agreement establishes completeness for the chain delivered to that recipient. A recognized omission marking or `chain_complete: false` defeats that requirement. An issuer can preserve every actor it received and still have received a partial chain. Neither chain shape nor silence establishes completeness.

A recipient enforcing a total-depth limit MUST establish that the complete chain fits, or obtain trusted evidence that its limit covers every visible and hidden hop. A recipient enforcing only visible depth counts the actors it received. [Introspection](#token-introspection) specifies filtering for a particular RS.

# Token Exchange {#token-exchange-processing}

On a request under {{RFC8693}} to which this profile applies, the AS MUST validate the subject token and any actor token under their respective credential profiles. For a delegated exchange it then selects a presenter transition. An implementation need support only the input and output types it advertises or configures. This document profiles JWT access tokens as exchange inputs. An opaque access token is outside the exchange input types defined here.

## Subject token {#token-exchange-input-processing}

The table uses suffixes of `urn:ietf:params:oauth:token-type:` for `subject_token_type`. Continuation carries an existing actor. Rebind establishes the presenter anew. The last column bounds the authority that the AS may issue.

| Subject token type | Continuation | Rebind | Scope ceiling |
|---|---|---|---|
| JWT assertion grant (`jwt`, or its profile's type) | Allowed | Only for an unbound grant | Its `scope` claim when present, otherwise what direct redemption would authorize |
| JWT access token (`access_token`) | Allowed | Supersedes the input binding | Token's effective scope |
| OpenID Connect ID Token (`id_token`) | Unavailable | Allowed | Subject's authority under local policy |
| Refresh token (`refresh_token`) | Unavailable | Requires proof of any input binding | Grant's authorized scope |

* **Assertion grant.** Apply [JWT assertion grants](#jwt-assertion-grants), including the grant profile's redemption restrictions on every exchange, even on rebind. ID-JAG uses `id-jag`. Its tenant, client, and resource restrictions apply under {{Section 4.4.1 of I-D.ietf-oauth-identity-assertion-authz-grant}}.
* **JWT access token.** Validate per {{Section 4 of RFC9068}}, including time validity. At least one audience MUST be one that policy permits this requester to exchange from this issuer. The AS need not be that audience. This check matters on rebind, where the requester need not possess the previous presenter's key.
* **ID Token.** Validate under {{OpenID.Core}}. The requester MUST authenticate and match an audience of the ID Token. Reject an ID Token containing `act`. An actor credential's scope can restrict the subject's authority but cannot establish it.
* **Refresh token.** Accept only a refresh token issued by this AS. Validate its status, requesting client, sender constraint, and any rotation or cross-client restrictions. Obtain the subject, authorized scope, and recorded chain from trusted grant state. A refresh token cannot serve as an actor credential.

## Actor token {#actor-tokens}

An `actor_token` identifies its party in its top-level `sub`. The AS MUST reject an actor token that contains `act`. It MUST validate any proof required by the credential type or its binding, including for bearer output. The chain to propagate comes from the subject token. If policy requires the new actor to match the inbound actor, failure to establish equivalence is an invalid input.

**JWT client assertion.** For `actor_token_type=urn:ietf:params:oauth:token-type:jwt`, the AS MUST identify exactly one supported actor-credential profile. A client assertion names the authenticating client in both `iss` and `sub`. The AS validates the registered client's private-key signature and the assertion under {{RFC7521}} and {{RFC7523}}, and verifies that policy permits its use as an actor credential. The actor pair derives from the client registration. The client can authenticate separately or submit the same assertion for both client authentication and actor identification. The AS MUST NOT reject the second use of the same assertion within that request as replay. When `client_assertion` and `actor_token` are different JWTs, the AS validates each for its own role.
{: #jwt-client-assertion-as-actor-token}

**JWT access token.** For `actor_token_type=urn:ietf:params:oauth:token-type:access_token`, validate under {{RFC9068}}. The AS MUST trust the issuer for the actor identity and accept at least one audience for actor credentials. That audience need not be the token endpoint. Use the token's (`iss`, `sub`), subject to the tenant rule in [Comparing identities](#identifier-reconciliation). A bearer actor token is acceptable only if its subject identifies the authenticated client.

## Authorized actor {#may-act}

A validated subject token's `may_act` ({{Section 4.4 of RFC8693}}) can authorize an independently identified actor. The AS MUST trust the issuer to authorize delegation for the subject and match the named actor under the validated tenant context. Use (`may_act.iss`, `may_act.sub`) if `may_act.iss` is present. Otherwise use (`subject_token.iss`, `may_act.sub`). A missing namespace or malformed explicit issuer makes this claim unusable. The issuer MUST NOT copy `may_act` into an output.

With an actor token, an unusable or absent `may_act` leaves the AS to establish another authorization basis. Without an actor token or another profile-defined actor source, the AS makes the following decision:

1. If the subject token permits continuation, carries a valid chain, and the requester meets the continuation evidence requirements below, use continuation. This takes precedence even if `may_act` names the client.
2. Otherwise the AS may establish the authenticated confidential client as actor when a usable `may_act` names that client. Derive the pair from the registration. If policy requires the client to become the new actor and this condition fails, reject with `actor_unauthorized`.
3. If no actor is established and no chain is present, process the request as non-delegated unless policy requires delegation. In that case reject with `actor_unauthorized`. A failed check on a supplied actor, its proof, or an inherited chain cannot yield a non-delegated token.

## Presenter transition {#token-exchange-presenter-model}

For a delegated exchange the AS MUST apply exactly one row, subject to the input-type rules above. If none applies, reject with `invalid_request`.

| Transition | Required evidence | Output |
|---|---|---|
| Bound continuation | No new actor source. Requester proves possession of the subject token's top-level binding. | Same presenter and binding. Bearer output is allowed only if policy permits removing the binding and the grant, request, and output-token rules allow it. |
| Bearer continuation | No new actor source or input binding. The authenticated requester matches the outermost actor. | Same presenter, bearer output. Reject with `invalid_request` if sender constraint is required. |
| Rebind | An actor token, the authorized-client procedure above, or a profile-defined source establishes the presenter. Verify any required presenter proof. | Apply [Output binding](#delegated-pop-validation) to the new presenter. |

Rebind includes an actor freshly established with the same pair. The AS still confirms its delegation and validates its evidence. The chain table then preserves the existing hop. On a non-delegated exchange the requester must prove any subject-token binding. If processing requires proofs from two different DPoP keys, reject with `invalid_request` unless an implemented profile specifies how to convey and verify both.

For Token Exchange, the AS MUST limit the output to the subject token's scope ceiling in the output vocabulary. If it cannot establish that ceiling, reject with `invalid_scope`. Issue for every requested audience and resource or reject with `invalid_target`, unless the output specification permits a subset. To request a JWT authorization grant, use `urn:ietf:params:oauth:token-type:jwt` or the grant profile's type, such as `urn:ietf:params:oauth:token-type:id-jag`.

# JWT assertion grants {#jwt-assertion-grants}

Apply this section when directly redeeming a JWT authorization grant carrying `act`, or using a JWT authorization grant as a subject token. A client authentication assertion is a different credential. The AS MUST distinguish the grant by the validation rules of its grant profile or its agreement with the issuer ({{Section 3.12 of RFC8725}}). For example, ID-JAG uses `typ=oauth-id-jag+jwt`.

1. Validate the grant under {{Section 3 of RFC7523}} and its grant profile. This profile requires `jti` on issuance and redemption. When the grant carries `act`, the AS MUST trust its issuer to assert this delegation from the subject to the outermost actor. Validate the chain under [Accepting a chain](#validate-inbound-chain). If nested actors or a recognized omission marking indicate prior delegation, the AS MUST reject unless it accepts pre-chained grants.
2. On direct redemption, carry the chain without adding an actor. For a grant without top-level `cnf`, the AS MUST reject with `invalid_grant` unless the authenticated client matches the current actor or the grant identifies that client as an authorized redeemer under its grant profile. The grant profile's own client-binding conditions also apply. In particular, ID-JAG requires the authenticated client to match its `client_id` even when that client is the actor.
3. Enforce the grant's sender constraint. When policy or the grant profile requires a bound grant, reject with `invalid_grant` if the required confirmation member is absent. Validate the presenter's proof against the grant's own top-level `cnf`. A locally registered key cannot replace it. Reject an unsupported confirmation method. A valid proof for the wrong input key yields `invalid_grant` on direct redemption.
4. Enforce single use for an assertion without an enforced grant-level sender constraint. Once token issuance succeeds, the AS MUST reject subsequent use of the validated (`iss`, `jti`) with `invalid_grant` throughout the assertion's acceptance window, including clock skew. Concurrent requests cannot both consume the assertion. A failed request does not consume it. Client authentication or proof used only for the output token does not establish a grant-level constraint.

A grant is *self-issued* when its issuer and its outermost actor identify the same entity under trusted namespace information. The AS establishes this identity from trusted issuer and namespace information. The AS MUST reject a self-issued grant with `invalid_grant` unless local policy or another specification enables it and evidence independent of the grant establishes the delegation. Deployments confine self-issued grants to a single trust domain. A self-issued grant is single-use even when sender-constrained, unless the enabling specification expressly permits reuse. Any permitted reuse of a bound grant requires verification of the grant binding on every redemption and remains subject to its grant profile.

Direct redemption uses the `jwt-bearer` or `jwt-dpop` grant type. The corresponding grant type URIs are `urn:ietf:params:oauth:grant-type:jwt-bearer` and `urn:ietf:params:oauth:grant-type:jwt-dpop`. An AS supporting `jwt-dpop` MUST reject `jwt-bearer` redemption of a grant carrying `cnf.jkt` with `invalid_grant` ({{Section 5.2 of I-D.parecki-oauth-jwt-dpop-grant}}). Verify a DPoP grant proof under {{Section 4.3 of RFC9449}} against that thumbprint. At the token endpoint the proof need not carry `ath`.

# Refresh and other grants {#delegated-token-issuance}

When issuing a refresh token for a delegated grant, the AS MUST record the issued chain and any omission marking as grant state. On the `refresh_token` grant it MUST issue the recorded chain and marking unchanged or reject the request. Refresh establishes no new actor. Expiry of an access token that previously carried the chain does not invalidate the grant.

The AS validates the refresh token under {{Section 6 of RFC6749}}. It may recheck trust in the issuer of the recorded actor pair and the recorded chain against current depth limits. If a recheck fails, the recorded chain cannot be carried, or the AS refuses refresh because a delegation on which the grant depends was revoked, return `invalid_grant`. A temporary failure reading state or evaluating policy is a server error. The same recorded state can supply an inbound chain on Token Exchange, where a failed recheck is `invalid_request` and the exchange can establish a new actor.

Outside Token Exchange, a grant can establish an actor from trusted authorization state that identifies the actor and its delegation. A client registration alone can do so only when it uniquely identifies one acting entity and supplies that authorization. For example, if the consent recorded for an authorization code authorizes a distinct client to act for the subject, the issuer MUST include that actor regardless of the requested scope. Redemption of a grant that carries a chain and refresh of a recorded grant follow their preservation rules.

# Output binding {#delegated-pop-validation}

In a delegated token, top-level `cnf` {{RFC7800}} binds the current actor's key or certificate. DPoP uses `cnf.jkt` {{RFC9449}} and mutual TLS uses `cnf.x5t#S256` {{RFC8705}}. A confirmation member inside `act` is extension data and does not bind the presenter.

The issuer MUST establish that the proposed key belongs to the current actor before binding a token to it. Possession alone proves only that the requester holds the key. Only the following evidence establishes that association:

* a validated input or grant already binding that actor to that key, including a refresh token whose actor-key association the AS established at issuance;
* the confirmation key in the actor's validated credential;
* authentication of the client as the actor, together with proof of that key in the same request;
* authorization state identifying the client as actor, together with a code bound to its key and a matching redemption proof ({{Section 10 of RFC9449}}); or
* a method specified by an implemented extension.

A DPoP proof proposes its key for output unless it serves only to prove an input binding. In that case the applicable grant or exchange rules determine whether it also requests output binding. Another proof can select a key under an applicable output profile. In the absence of a proof selecting the output binding, registration for certificate-bound access tokens requests binding to the client's certificate. DPoP or mTLS registration asks for binding and carries the requirements of its own mechanism.

On rebind a proof used only for the input binding does not select an output key. A DPoP proof with a key established as the new actor's does select it, even when it also satisfies the input binding. On bound continuation the proposed key is the existing binding, whatever other proof the request carries. On authorization code redemption a proof matching a DPoP-bound code requests DPoP binding. On the refresh grant a DPoP proof requests binding even if it also proves the refresh token's binding.

| Condition | Issuer action |
|---|---|
| Actor's key established, and binding requested or required | On rebind and grants other than Token Exchange, the issuer MUST bind the output to that key and verify the required presenter proof. Continuation follows [Presenter transition](#token-exchange-presenter-model). |
| Actor's key cannot be established and binding is required | Reject with `invalid_request`. This includes direct redemption of an unbound delegated assertion when the client requests binding. |
| Actor's key cannot be established and binding is optional | A bearer access token is permitted. For a non-access-token output with `token_type=N_A`, reject with `invalid_request` unless its output specification expressly permits an unbound token. |

Mandatory binding of a requested, established key narrows the output choice in {{Section 5 of RFC9449}} and the unbound ID-JAG cases in {{Section 9.11 of I-D.ietf-oauth-identity-assertion-authz-grant}}. A client can detect a DPoP downgrade from the access token type. A certificate-bound access token also uses the Bearer scheme. Grant profiles that require a particular output binding retain that requirement.

# Resource server processing {#resource-server-processing}

An RS evaluates a request as delegated when the token carries `act` or the operation requires delegated access. For a request under this profile, the RS MUST perform the following checks, whether it validates a JWT locally or obtains claims by introspection.

1. **Validate the token and presenter.** Validate a JWT access token under {{Section 4 of RFC9068}}, including its intended audience and applicable time limits. For introspection, require an active response from a trusted AS. Validate top-level `cnf` using the indicated method, including {{Section 7 of RFC9449}} or {{Section 3 of RFC8705}} as applicable. Reject an unsupported binding. A DPoP proof accompanying a token without `cnf` does not convert it into a bound token.
2. **Validate the actor.** Require a conforming `act` chain and trust in the token issuer to assert the outermost actor pair. Reject a current actor that identifies the subject. Where policy requires an identifier such as `client_id` or `azp` to match the actor, use [Comparing identities](#identifier-reconciliation). Apply the visible-depth limit and any completeness or total-depth requirements. Where the operation requires delegated access, absence of `act` is an invalid token. An operation that also accepts ordinary access tokens can process a token without `act` as non-delegated.
3. **Authorize the request.** The RS MUST establish both that the subject has authority for the operation and that the current actor may exercise that authority for that subject. Scope suffices for the actor check only if the RS trusts the issuer to grant that scope for the subject and actor together. Otherwise the RS needs another basis, such as a registered delegation for the pair.

## Authorization failures {#actor-authorization}

The following responses apply to access tokens, including when validated by introspection:

| Failure | Response |
|---|---|
| Invalid token, missing required actor, self-delegation, untrusted pair, failed chain-policy check, or certificate mismatch | HTTP 401, `invalid_token` |
| Failed DPoP proof | HTTP 401 under {{Section 7 of RFC9449}} |
| Missing required scope | HTTP 403, `insufficient_scope` under {{RFC6750}} |
| Other subject denial | Same response as for ordinary access to the operation |
| Required scope present, but a required identity match fails | HTTP 403, `actor_unauthorized` |
| Subject authorized, but the actor check concludes without establishing permission for the pair | HTTP 403, `actor_unauthorized` |
| Temporary failure prevents a required mapping, evidence, or authorization decision | HTTP 5xx |

An RS MUST NOT disclose actor-specific rejection details beyond the error code outside its trust domain.

## Introspection {#token-introspection}

An active introspection response for a delegated token MUST include `sub`, the issued `act` chain, and effective `scope`. Include `iss` when the AS has a stable issuer identifier, `sub_profile` when present in the authorization context, and top-level `cnf` for a bound token. The RS applies the same authorization and proof checks as for equivalent JWT claims.

For privacy, the AS MAY omit inner actors from the response to a particular RS. It MUST retain the current actor. The optional boolean `chain_complete` describes the chain delivered to that RS:

| Value | When to return it |
|---|---|
| `false` | Required if the AS filters actors in this response or knows that the issued token omitted actors. For known issuer omission, also return the agreement's marking. |
| `true` | Permitted only if the AS established completeness at issuance and returned every actor. For example, it established every actor itself or received trusted evidence covering the inherited chain. |
| Absent | Makes no claim. Omit the member when completeness is unknown and no condition requires `false`. |

Filtering leaves the issued token intact. An RS receiving an active response with `chain_complete: false` and no `act` MUST reject with HTTP 401 and `invalid_token`. A partial chain can still support authorization of the outermost actor when the RS's chain policy permits it. A revoked token returns an inactive response under {{RFC7662}} without actor or classification information.

# Token endpoint errors {#actor-profile-error-responses}

Use the token error response of {{Section 5.2 of RFC6749}}. Invalid inputs include malformed or untrusted credentials, invalid actor structures, failed required identity matches other than the [`may_act` check](#may-act), excessive inbound depth, and an inherited chain that the issuer cannot carry. A valid proof for a different key than the required input binding is also an invalid input.

| Request | Input-validation error |
|---|---|
| Token Exchange | `invalid_request`. For an assertion grant, this also replaces `invalid_grant` on direct redemption. ID-JAG redemption restrictions yielding `access_denied` likewise map to `invalid_request`. Declining a requested resource that ID-JAG permits is `invalid_target`. |
| Direct assertion redemption | `invalid_grant` |
| Authorization code | `invalid_request`, or `invalid_grant` for an invalid, expired, or revoked code |
| Refresh | `invalid_request`, or `invalid_grant` for an unusable refresh token or recorded grant as specified in [Refresh](#delegated-token-issuance) |
| Extension grant | The extension's error, otherwise `invalid_request` |

A proof failure that also fails client authentication uses `invalid_client`. For an invalid proof use the proof mechanism's error, such as `invalid_dpop_proof` or the `use_dpop_nonce` challenge. For a missing proof use the mechanism's missing-proof error. If the mechanism supplies no applicable error, use the input-validation error. Under `jwt-dpop`, a missing DPoP proof yields `invalid_dpop_proof` or a nonce challenge, except that the ID-JAG profile specifies `invalid_grant` for a grant carrying `cnf`.

When several errors apply, return one from the earliest applicable group:

1. Client-authentication and proof-mechanism errors.
2. Input-validation failures, unusable refresh grants, and other `invalid_request` errors. Report inability to establish the output key only if no other error in this group applies.
3. `invalid_target`, `actor_unauthorized`, or `invalid_scope`, as specified at the failing check.

A temporary failure that prevents a required decision yields a server error. This distinction allows the client to retry without discarding a valid grant.

# Discovery {#metadata-and-discovery}

## Authorization server metadata {#authorization-server-metadata}

An AS can advertise the following in its {{RFC8414}} metadata:

* `authorization_grant_profiles_supported` is defined in {{I-D.ietf-oauth-identity-assertion-authz-grant}}. An AS that processes JWT authorization grants under this profile SHOULD include `urn:ietf:params:oauth:grant-profile:actor-profile`. An AS advertising it MUST also list each grant type it accepts for direct redemption in `grant_types_supported`.
* `actor_profile_token_exchange` is an OPTIONAL JSON object. Its optional members `subject_token_types_supported`, `actor_token_types_supported`, and `requested_token_types_supported` are arrays of token-type URI strings accepted in the corresponding request parameters. Absence makes no claim about support. An advertisement does not promise that every combination is accepted.
* An AS supporting entity classification can advertise accepted actor types in `entity_profiles_supported.actor` under {{I-D.mora-oauth-entity-profiles}}.

## Protected resource metadata {#protected-resource-metadata}

`actor_profile_required` is an OPTIONAL boolean in {{RFC9728}} metadata. True means delegated access to the resource requires conforming actor information. False or absent makes no claim. An RS expecting this information SHOULD advertise true. It can advertise true conservatively for a resource with different requirements on individual paths.

If the AS knows the resource requires this information, it MUST reject with `invalid_target` a request that would issue a nonconforming delegated token. An opaque token satisfies the requirement if a documented introspection path supplies equivalent claims. The boolean alone does not establish that path or require delegation for ordinary requests.

# Extensions {#companion-profile-extensibility}

A profile defining an input specifies its type, unambiguous recognition, issuer trust, validation, replay handling, and required proofs. For a bound input, it specifies whether its proof also requests output binding. For a subject token it also specifies its authority ceiling, when continuation or rebind is allowed, and which input bindings survive. A grant profile specifies whether redemption preserves the chain or establishes a new actor and how it reports failure. An actor source specifies when it applies, how it authenticates the actor, derives its pair, and proves the presenter. An additional actor-key method must specify how the issuer establishes key ownership.

An output profile specifies how recipients find the issuer, chain, and binding and validate them. Extensions MUST preserve the meanings of the subject, actor pair, chain order, and top-level confirmation. A profile adding per-hop evidence specifies alignment, partial coverage, and behavior after omission or introspection filtering. It cannot treat the nested chain itself as independent provenance. Implementations ignore unrecognized extension claims and metadata unless another applicable specification or agreement assigns them meaning.

# Security Considerations

* **Issuer and actor trust.** A valid signature establishes the token issuer. Trust to assert an actor namespace, translate a subject, and authorize a delegation are separate policy decisions. Using client identity as a substitute for actor identity can give one client the privileges of another actor sharing its registration.
* **Rebind.** Superseding an access token's input binding does not demonstrate the previous presenter's consent. The requester, audience, actor proof, and delegation checks in [Token Exchange](#token-exchange-processing) limit who can obtain the new token. Cross-domain actors SHOULD NOT receive the rights of local actors without an explicit trust decision.
* **Revocation.** Revoking a token under {{RFC7009}} does not revoke the delegation in every derived token. An AS with authoritative knowledge of a revoked delegation SHOULD refuse issuance, continuation, or refresh that relies on it. If policy requires checking a delegation, the AS MUST check it at any position using its own records or independently verifiable evidence. Short token lifetimes and up-to-date introspection limit how long an earlier decision remains effective.
* **Identity continuity.** Key rotation and namespace migration can change an actor identifier. Authorization records tied to the previous pair require a trusted mapping or a new grant. Identifiers used for delegation should never be reassigned.

# Privacy Considerations

A chain discloses who acted for a subject and can reveal service relationships across domains. Limit audiences and include only optional actor information recipients need. A pairwise subject identifier can reduce correlation. Filtering the introspection response lets the AS limit disclosure for one recipient while preserving the issued chain.

# IANA Considerations

## OAuth URI Registration {#iana-oauth-uri}

This document requests IANA to register the following value in the "OAuth URI" registry:

*  URN: `urn:ietf:params:oauth:grant-profile:actor-profile`
*  Common Name: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document

## OAuth Authorization Server Metadata Registry

This document requests IANA to register the following value in the "OAuth Authorization Server Metadata" registry ({{RFC8414}}):

*  Metadata Name: `actor_profile_token_exchange`
*  Metadata Description: JSON object advertising coarse Token Exchange capabilities for requests in which actor-profile processing can apply
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document

## OAuth Protected Resource Metadata Registry

This document requests IANA to register the following value in the "OAuth Protected Resource Metadata" registry ({{RFC9728}}):

*  Metadata Name: `actor_profile_required`
*  Metadata Description: Boolean indicating that delegated access to the resource requires actor information conforming to this profile
*  Change Controller: IETF
*  Reference: [Protected Resource Metadata](#protected-resource-metadata) of this document

## OAuth Error Registry {#iana-error-codes}

This document requests IANA to register the following value in the "OAuth Extensions Error Registry" ({{Section 11.4 of RFC6749}}):

*  Error Name: `actor_unauthorized`
*  Error Usage Location: token error response, resource access error response
*  Related Protocol Extension: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Error Responses](#actor-profile-error-responses) of this document

## OAuth Token Introspection Response Registry

This document requests IANA to register the following value in the "OAuth Token Introspection Response" registry ({{Section 3.1 of RFC7662}}):

*  Name: `chain_complete`
*  Description: Boolean indicating whether the `act` delegation chain in the introspection response is complete.
*  Change Controller: IETF
*  Reference: [Token Introspection](#token-introspection) of this document

--- back

# Example

Alice authorizes a reporting service to read invoices. The service authenticates at the AS and presents its client assertion as an actor token with Alice's access token as the subject token. The AS verifies the input audience and Alice's authorization of the service. It verifies the service's DPoP proof and associates the key with the authenticated service. Relevant claims of the resulting JWT access token are:

~~~json
{
  "iss": "https://as.example",
  "sub": "alice",
  "aud": "https://invoices.example",
  "client_id": "reports",
  "scope": "invoices.read",
  "act": { "iss": "https://as.example", "sub": "reports" },
  "cnf": { "jkt": "0ZcOCORZNYy9ZhHiZN..." }
}
~~~

The invoices API validates the access token and the DPoP proof, checks Alice's access, and checks that `reports` may read invoices for Alice. If the AS also issued the service a refresh token, a successful refresh retains the same parsed `act` value.

The invoices API then needs an invoice from the archive API. It authenticates to the archive AS as `invoices-client` and presents the first access token as its subject token. As its actor token, it presents a separate, non-delegated JWT access token issued by `https://services.example` to identify `invoices-api`, and proves possession of that token's DPoP key.

The archive AS validates both inputs and permits the invoices API to exchange tokens addressed to it. It establishes Alice's identity in its namespace through a trusted mapping and confirms that the invoices API may read archived invoices for her. The following claims from the issued JWT access token show the new presenter binding and the inherited chain:

~~~json
{
  "iss": "https://archive-as.example",
  "sub": "alice-417",
  "aud": "https://archive.example",
  "client_id": "invoices-client",
  "scope": "invoices.read",
  "act": {
    "iss": "https://services.example",
    "sub": "invoices-api",
    "act": { "iss": "https://as.example", "sub": "reports" }
  },
  "cnf": { "jkt": "r5ZPjBt36hfR4sv2..." }
}
~~~

The archive API validates the token and the invoices API's DPoP proof. It checks that `alice-417` may read the invoice and that the actor (`https://services.example`, `invoices-api`) may do so for her. The reporting service appears in the chain as the prior actor.

# Acknowledgments
{:numbered="false"}

The author thanks the OAuth Working Group for its work on token exchange, assertion grants, sender-constrained tokens, and delegation transparency.

# Document History
{:numbered="false"}

The RFC Editor is requested to remove this section before publication.

-03

* Reorganized the profile around actor identification, issuance, presenter binding, and resource access. Moved Transaction Token, workload credential, and Transaction Token Service processing to a companion.
* Defined profile selection, tenant-scoped actor identifiers, validation of inherited chains, and positive evidence for completeness and total depth.
* Specified presenter transitions, actor-key evidence, unbound assertion redemption, self-issued grant replay, refresh state, and errors by grant. Required authorization of the subject and outermost actor on each request accepted as delegated.

The history through -02 appears in the [published -02 draft](https://www.ietf.org/archive/id/draft-mcguinness-oauth-actor-profile-02.html).
