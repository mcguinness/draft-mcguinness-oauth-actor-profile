---
title: "OAuth Actor Profile for Delegation"
abbrev: "OAuth Actor Profile"
category: std
docname: draft-mcguinness-oauth-actor-profile-latest
submissiontype: IETF
number:
ipr: "trust200902"
pi:
  sortrefs: yes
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
  RFC7519:
  RFC7521:
  RFC7523:
  RFC7800:
  RFC8705:
  RFC8707:
  RFC7662:
  RFC8414:
  RFC9728:
  RFC8693:
  RFC9068:
  RFC9449:
  ID-JAG:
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

  JWT-DPOP-GRANT:
    title: "OAuth 2.0 JWT Authorization Grant with DPoP Binding"
    author:
     -
        fullname: Aaron Parecki
        organization: Okta
    date: 2026-10-30
    seriesinfo:
      Internet-Draft: draft-parecki-oauth-jwt-dpop-grant-02
    target: https://www.ietf.org/archive/id/draft-parecki-oauth-jwt-dpop-grant-02.txt

informative:
  RFC8725:
  RFC8792:
  I-D.ietf-oauth-identity-chaining:

...

--- abstract

This document profiles the OAuth 2.0 Token Exchange `act` claim for delegated access.  It requires issuer-scoped actor identifiers in JSON Web Token (JWT) assertion grants and JWT access tokens.  It specifies how authorization servers identify and authorize actors, preserve delegation chains during token exchange, assertion redemption, and refresh, and bind sender-constrained tokens to the current actor's key or certificate.  It also specifies how resource servers validate delegated requests.

--- middle

# Introduction

When a service calls an API on behalf of a subject, the API decides whether the subject has authority for the operation and whether the service may exercise that authority.  One OAuth client registration can serve several actors, so `client_id` alone cannot answer the second question.

OAuth 2.0 Token Exchange {{RFC8693}} defines the `act` claim, whose outermost object identifies the current actor, and permits nested `act` objects for prior actors.  Token Exchange also permits an actor object to omit `iss`.  This profile requires both `act.iss` and `act.sub` so that recipients can identify the actor in its namespace.  The top-level `sub` identifies the subject.

Alice authorizes a travel assistant to book a trip.  Her enterprise authorization server issues an Identity Assertion JWT Authorization Grant (ID-JAG) naming the assistant as actor, and the assistant redeems the grant at the travel provider's authorization server for an access token to call the booking tool.  The booking tool then uses its own credential to exchange that token for one addressed to the inventory service.  Alice remains the subject, the tool becomes the current actor, and the assistant becomes a prior actor.

The following excerpt shows the subject and actor claims in the inventory access token.

~~~json
{
  "sub": "https://idp.enterprise.example/users/alice",
  "act": {
    "sub": "booking-tool",
    "iss": "https://as.travel-provider.example",
    "act": {
      "sub": "https://agents.enterprise.example/travel-assistant",
      "iss": "https://as.enterprise.example"
    }
  }
}
~~~
{: #delegation-chain-in-the-inventory-access-token title="Delegation Chain in the Inventory Access Token"}

The inventory service checks that Alice may check inventory and that the booking tool may do so for her.

{{RFC8693}} leaves open how an issuer establishes an actor from a credential, preserves that identity across token types, and binds the resulting token to the presenter.  Deployments also need a way to advertise support for those rules.

This document defines:

*  Issuer-scoped actor identifiers.
*  Rules for validating, extending, and preserving actor information when tokens are exchanged or reissued.
*  Presenter continuation and rebind rules for sender-constrained tokens, including upgrades from bearer tokens.
*  Resource server authorization of the subject and the outermost actor, identified by (`act.iss`, `act.sub`), and metadata for advertising profile support.
*  Extension points for companion profiles that provide additional delegation evidence.

This profile applies to human, service, workload, and AI agent delegation.  The requirements of the underlying specifications, including {{RFC8693}}, {{RFC9068}}, and {{RFC9449}}, continue to apply unless this document states otherwise.

[Cross-Domain Delegation Example](#cross-domain-delegation-example) gives the requests for the travel-booking flow, and [Service-to-Service Delegation Example](#service-to-service-delegation-example) gives a shorter flow with a resource server decision and a refresh.

## Related Work

Identity Chaining {{I-D.ietf-oauth-identity-chaining}} propagates subject identity across trust domains and can be combined with this profile's actor representation.  ID-JAG {{ID-JAG}} permits `actor_token` inputs but leaves their processing, and whether the issued grant carries `act`, to future profiles or extensions; this document is one such profile.

# Conventions and Definitions {#conventions-and-definitions}

{::boilerplate bcp14-tagged}

This document uses the OAuth terminology defined in {{RFC6749}} and {{RFC8693}}.  AS and RS denote authorization server and resource server.  DPoP denotes Demonstrating Proof of Possession and mTLS denotes mutual TLS.

Actor:
: A party acting for the subject.  The outermost `act` identifies the current actor, also called the outermost actor.  Nested `act` objects identify prior actors.

Subject:
: The principal whose authority is exercised, identified by `sub`.

Presenter:
: The party designated to present a token: for a delegated token, the outermost actor.  A sender constraint lets a recipient verify that the presenting party holds the presenter's key; a bearer token does not identify its holder.  A Token Exchange requester can differ from the `subject_token`'s presenter.

Continuation:
: A Token Exchange that carries the chain forward and keeps the `subject_token`'s presenter without establishing a new actor ({{presenter-transitions}}).

Rebind:
: A Token Exchange that establishes a new actor as presenter, possibly with the same pair as the inbound outermost actor ({{presenter-transitions}}).

Delegated-Access Requirement:
: A resource policy under which a path or operation requires delegated access: the RS permits the request only when it establishes that a distinct actor is authorized to act for the subject.

Grant Profile:
: A specification for issuing and redeeming JWT assertion grants, such as ID-JAG {{ID-JAG}}.

Examples can omit unrelated details.  Dot notation identifies nested members, such as `act.sub`.

# Applicability {#applicability}

Conformance to this profile is required for a token or assertion on a path where the applicable grant profile or local policy requires it, and for a delegated token addressed to a resource that [requires this profile](#protected-resource-metadata).

An issuer can also elect this profile by configuration.  The issuer makes this choice before validating a request.

This profile applies to a request when conformance is required or the issuer elects it.  Otherwise the applicable grant and token specifications govern, even for inputs carrying `act` with or without `iss` ({{Section 4.1 of RFC8693}}).

For delegated issuance, the AS applies each resource's [required profiles](#protected-resource-metadata), whether or not they include this one.

Companion profiles can add credentials ({{extension-points}}).  An AS need not support every combination.  Opaque access tokens as exchange inputs are outside this profile's interoperable scope.

| Role | Credentials |
|------|-------------|
| Token Exchange [`subject_token`](#subject-tokens) | JWT assertion grant, JWT access token, ID Token, refresh token |
| Token Exchange [`actor_token`](#actor-tokens) | [JWT client assertion](#jwt-client-assertion), [JWT access token](#jwt-access-token-as-actor-credential) without `act`, [JWT assertion grant](#jwt-assertion-grant-as-actor-credential) without `act` |
| Issued token | JWT assertion grant, JWT access token, opaque access token with equivalent [introspection](#token-introspection) |
{: title="Credentials Covered by This Document"}

# Actor Representation {#actor-representation}

## Actor Object {#actor-object}

A conforming actor object is the JSON object value of an `act` claim with the following members.

~~~
act-object = {
  "sub"   : StringOrURI,
  "iss"   : StringOrURI,
  ? "act" : act-object,
  * StringOrURI => any        ; extension members
}
~~~

`sub`:
: REQUIRED.  The actor's identifier ({{Section 4.1 of RFC8693}}).

`iss`:
: REQUIRED.  For every identifier scheme, `act.iss` MUST identify the issuer or namespace that assigned or asserted `act.sub`.  Implementations MUST NOT interpret it as identifying the token or credential issuer or the hop that added the actor, even if these coincide.

`act`:
: OPTIONAL.  The preceding actor's object.  An actor object conforms to this profile only when every actor object nested within it also conforms.

Issuers and recipients MUST ignore unrecognized actor members unless defined by specification or local policy.  Extension members identify or describe the actor ({{Section 4.1 of RFC8693}}) and follow {{Section 4 of RFC7519}} for names.  If policy depends on an extension member, recipients MUST NOT treat its absence or an unrecognized value as satisfying that policy.

Per-actor confirmation members such as `act.cnf` are extension data with no proof-of-possession semantics here.  An inherited value can differ from top-level `cnf`.

An actor object without `iss` conforms to {{RFC8693}} but not to this profile.  Implementations MUST NOT infer semantics for its absent claims.  A recipient MUST reject a token or assertion containing such an object if [conformance is required](#applicability) or the recipient is an issuer that elects or is required to issue a conforming token.

## Actor Identity {#actor-identity}

| Claim | Role |
|-------|------|
| Top-level `sub` | The subject |
| Outermost (`act.iss`, `act.sub`) | The current actor's identifier |
| Inner `act` objects | Prior actors, most recent first |
| `client_id`, `azp` | The OAuth client |
| Top-level `cnf` | The current presenter's key or certificate |
{: title="Roles of Delegation Claims"}

The pair (`act.iss`, `act.sub`) is the actor's canonical identifier and SHOULD remain stable across presenter key rotation.  A thumbprint as `act.sub` changes on rotation.  Reassigning the pair can give another actor authority under delegations keyed to it.

Changing an identifier alone does not invalidate issued tokens.  Delegations and policy entries keyed to the old identifier transfer only by explicit association.

A token cannot represent delegation if the outermost actor identifies the subject.  This occurs if the actor's pair exactly equals the token's (`iss`, `sub`) or if [Identifier Reconciliation](#identifier-reconciliation) establishes that both identify the same entity.

A recipient MUST NOT infer delegation from client identity alone.  Implementations MUST NOT substitute `client_id`, `azp`, or other client identity signals for a present `act`.

## Identifier Reconciliation {#identifier-reconciliation}

Using any validated tenant context, two identifiers identify the same entity if configured mapping rules establish that they do, or if they are equal and trusted context establishes that the same authority assigned both in one namespace in which they are unique.  String similarity and shared naming patterns satisfy neither condition.  If neither condition holds, an implementation MUST treat the identifiers as distinct and MUST reject a request or token whose processing requires them to identify the same entity.

## Delegation Chains {#delegation-chains}

Chains MUST use nested `act` objects ({{Section 4.1 of RFC8693}}).  Depth counts hops, one per object.  The inbound chain comprises the input's entire `act` structure.  Each token carries one linear chain, with separate tokens for concurrent delegations.  In a complete chain, the innermost actor is the first actor authorized for the subject.

Visible hops are those that a recipient receives after any [omission](#omitting-prior-actors) or introspection filtering.  A known omission means that at least one prior actor is known to be absent from the delivered chain.  A party knows of an omission if it removed a prior actor or learned of the omission from trusted information, including a recognized signal or `chain_complete: false`.

Only a trusted positive assertion, such as [`chain_complete: true`](#token-introspection), or a profile or trust agreement whose guarantee covers the chain as delivered, including any introspection filtering, establishes a chain as complete.  A recipient MUST NOT otherwise treat a chain as complete.  A known omission overrides a general guarantee.  Neither chain shape nor absence of an omission signal establishes completeness.

Implementations MUST set and enforce a local maximum on visible hops (the depth limit) and can also require a complete chain (a complete-chain requirement).  A chain passes the depth limit if its visible hops do not exceed that limit, even when the chain is known to be incomplete, and passes a complete-chain requirement only when it is established as complete.  Implementations MUST reject a chain that fails either policy that they apply.  For a chain that the AS recorded for a refresh token, see [Validating an Inbound Chain](#validating-an-inbound-chain).

Depth one is the interoperable minimum.  On paths configured to extend inherited chains, issuers MUST NOT refuse to extend visible depth one to two solely because of the depth limit.  On paths accepting nested chains, recipients MUST NOT reject visible depth two on that ground alone.

## Omitting Prior Actors {#omitting-prior-actors}

By default, an issuer preserves the whole chain or rejects the request.  The `refresh_token` grant never omits actors ({{refresh-token-grant}}).  Otherwise, an issuer MAY omit inner actors only if both conditions hold.

*  An applicable omission extension permits it.
*  The extension binds every party that relies on the issuer's chains, including recipients of derived tokens, to recognize the omission, and binds downstream issuers to carry its signal forward.

For JWTs, the extension MUST define signaling and propagation.  This profile alone cannot interpret the signal.

An issuer aware of an inbound omission MUST carry it into the issued token under an extension meeting both conditions, or reject the request with the [grant-specific error](#token-endpoint-errors-by-operation).  This section's rules also apply in Token Exchange with a refresh token as `subject_token`.

An issuer omitting actors has four obligations.

*  It MUST first validate the inbound chain and construct the issued chain ({{issuing-a-delegated-token}}), including the depth checks.
*  It MUST omit only whole inner actor objects, keeping the rest in order and unchanged apart from their nested `act`.
*  It MUST NOT remove `act` or the outermost actor.
*  It MUST signal omission in the issued token as the extension specifies.

The omission extension also defines how recipients process a chain with a signaled omission.

# Issuing a Delegated Token {#issuing-a-delegated-token}

For every token issued under this profile, the AS MUST perform the following steps.

1.  Validate the inputs under the applicable grant and input-type rules.  See [Token Exchange](#token-exchange), [JWT Assertion Grants](#jwt-assertion-grants), and [Authorization Code and Refresh Token Grants](#authorization-code-and-refresh-token-grants).  Validate any [inbound chain](#validating-an-inbound-chain).
2.  Identify any [new actor or carried chain](#identifying-the-actor).
3.  Apply the [Delegation Check](#delegation-check), including the authority limit.
4.  Construct [`act`](#constructing-the-issued-chain).
5.  Apply [presenter binding](#delegated-pop-validation) where applicable.
6.  Issue the token ({{token-contents}}).

If step 2 identifies neither a new actor nor a chain, the following rules apply.

*  If [delegation is required](#delegation-check), the AS rejects the request.
*  Otherwise, the AS applies the grant rules and [non-delegated processing](#identifying-the-actor), including [Presenter Transitions](#presenter-transitions) for Token Exchange.

The AS MUST validate inputs before relying on their claims and MUST finish all checks before issuance.  For multiple failures, see [Token Endpoint Errors](#token-endpoint-errors).

## Validating an Inbound Chain {#validating-an-inbound-chain}

An input carrying `act` is a carrier token.  For a `subject_token` or JWT assertion grant carrying `act`, the AS MUST reject the input as an [input-validation failure](#token-endpoint-errors-by-operation) unless it implements this document's or a companion profile's validation rules for that type.  Recognizing the type URI is insufficient.

The AS MUST validate the carrier token under its type's rules before reading actor claims.  It MUST then reject the input as an input-validation failure if any of the following holds.

*  A visible [actor object](#actor-object) fails structural validation.
*  Local policy does not trust the carrier issuer to assert the outermost pair.
*  The outermost actor [identifies the subject](#actor-identity).
*  The chain fails the AS's [depth limit](#delegation-chains) or a complete-chain requirement that the AS applies.

Validating a refresh token issued by the AS also validates the chain it recorded for that token.  Any complete-chain requirement still applies.  Local policy determines whether the AS rechecks trust in the issuer that asserted the recorded outermost pair and whether it rechecks the current depth limit.  The AS repeats no other checks above.

A failed recheck makes the refresh token unusable ({{token-endpoint-errors-by-operation}}).  Temporary inability to recheck is a server error ({{token-endpoint-errors}}).

Inner actor objects are prior-actor context, kept for audit and downstream use; the carrier token's signature is their only endorsement.  The AS MAY rely on the validated carrier and issuer trust instead of validating each hop.  It MUST NOT treat prior actors as independently authenticated.  They are informational only ({{Section 4.1 of RFC8693}}).  No AS or RS uses them for access control, including scope.  Structural checks, including depth and local repetition limits, still apply.

## Identifying the Actor {#identifying-the-actor}

Only the sources in the following table, and a source that a companion profile defines for any grant ({{extension-points}}), establish a new actor.  Carrying a chain forward establishes no new actor.  A rebind can establish the same actor pair again [without adding a hop](#constructing-the-issued-chain).

| Grant | New actor | Carry forward |
|---|---|---|
| [Token Exchange](#presenter-transitions) | Validated [`actor_token`](#actor-tokens) | Continuation |
| [Authorization code](#authorization-code-grant) | Client established as distinct actor by an [independent delegation basis](#delegation-check) | None |
| [JWT assertion grant request](#delegation-in-the-assertion) | None | Assertion carries `act` |
| [`refresh_token` grant](#refresh-token-grant) | None | Recorded chain |
| Grant type covered by a [companion profile](#extension-points) | As specified | As specified |
{: title="Identifying the Actor by Grant"}

If the request neither establishes a new actor nor carries a chain, the AS MUST NOT include `act`.  It MUST NOT infer delegation or designate the client as actor solely from differing `sub` and `client_id` or the absence of actor credentials.

The AS MUST derive a new actor's (`act.iss`, `act.sub`) as follows.

*  For a client established by JWT client assertion or delegation basis, the pair is the registering AS's issuer identifier and the client's `client_id`, subject to the namespace rules below.
*  For a JWT access token or JWT assertion grant, the pair is its `iss` and `sub`, subject to tenant scoping.
*  For a source that a companion profile defines, the pair is as that profile specifies.

When an actor credential's issuer scopes `sub` by tenant, `act.sub` is the credential's `sub`, and the AS uses validated tenant context to select as `act.iss` a stable identifier for that issuer's [tenant namespace](#actor-tokens), such as a tenant-specific issuer identifier that the issuer defines.

A pair derived from `client_id` MUST identify one actor across all tenants served by the AS.  The AS uses a stable client-namespace identifier as `act.iss` for every pair derived from a given `client_id` in either of the following cases.

*  Client identifiers are unique only within a tenant.  The namespace is then that tenant's.
*  Using the AS issuer identifier could collide with another entity's (`iss`, `sub`) in a token the AS issues.

When the request requires the client as actor and any [actor credential](#actor-tokens) presented is valid, the AS MUST reject the request with `actor_unauthorized` if the AS lacks a required client-namespace identifier or if the client's `client_id` is not a valid StringOrURI ({{Section 2 of RFC7519}}).

A pair derived from a client's `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).

The AS MUST reject the request as an input-validation failure if the new actor's pair equals the input subject's (`iss`, `sub`) in a namespace where that pair is unique, or [reconciliation](#identifier-reconciliation) otherwise identifies the actor as that subject.

## Delegation Check {#delegation-check}

The check depends on [how the actor was established](#identifying-the-actor).

*  For a new actor, the AS MUST confirm under local policy that the actor is authorized to act for the subject.
*  For a carried chain, the AS SHOULD evaluate the preserved relationship.

The AS MUST reject the request if local policy prohibits the relationship or a required check fails to establish it.

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  A policy rule can cover a class of acting parties.  Outside Token Exchange, a client registration MAY serve as a basis only if it identifies one acting entity and the AS can derive the actor's identifier from the registration alone.  In Token Exchange, a basis authorizes an actor only after a source of a new actor has established that actor.

When the AS knows that policy requires delegation for a client and operation (a delegation requirement), it MUST enforce that requirement on every grant type the policy covers.  It rejects any request that fails the requirement, including an otherwise valid JWT assertion grant without `act`.

Grant and input rules set the available authority.  The AS MUST limit delegated authority to what the outermost actor is authorized to exercise for the subject.  Changing actor or key never expands authority.

An AS with authoritative knowledge of revocation SHOULD refuse to issue a token relying on the revoked delegation at any depth, including on continuation and refresh.  The AS determines reliance from trusted state, such as a recorded delegation basis, without relying on nested `act`.

For denials and scope limits, see {{token-endpoint-errors-by-operation}}.

## Constructing the Issued Chain {#constructing-the-issued-chain}

When carrying a chain forward or establishing a new actor with the exact (`act.iss`, `act.sub`) of the inbound outermost actor, the AS MUST issue the inbound chain as `act`.  For every other new actor, including a match by mapping alone, the AS MUST add a new outermost object and nest any inbound chain inside it.

The AS MUST carry every inherited actor object and member unchanged, except as [Omitting Prior Actors](#omitting-prior-actors) permits.  A chain, object or member is unchanged when its parsed JSON value equals the original's, including every nested actor object and extension member; member order and whitespace can differ.

For a new actor, the AS MUST NOT issue a token whose (`iss`, `sub`) equals the actor's pair.  The AS returns `actor_unauthorized` unless [input subject matching](#identifying-the-actor) already caused rejection.

If adding the actor would exceed the [depth limit](#delegation-chains), the AS MUST reject the request with `invalid_request` rather than truncate the chain.

For any other inability to construct the chain, the AS MUST reject the request as an [input-validation failure](#token-endpoint-errors-by-operation).  This includes a carried outermost actor identifying the issued subject, for example after namespace translation.

## Presenter Binding {#delegated-pop-validation}

In delegated tokens, top-level `cnf` ({{RFC7800}}) identifies the outermost actor's key or certificate.  With DPoP or mTLS, `cnf.jkt` or `cnf.x5t#S256`, respectively, MUST identify it.  A recipient MUST NOT treat a token carrying top-level `cnf` as bearer solely because it cannot process the confirmation method.

Proof of possession shows that the requester holds a key, not whose key it is.  The AS MUST NOT bind a delegated token to a key or certificate it has not established as the outermost actor's.  The proposed key is the key or certificate requested for output.

The client requests output binding if any of the following holds.

*  The request carries a DPoP proof ({{RFC9449}}).
*  The request carries proof under a deployment or companion profile mechanism for output binding.
*  No proof selects an output binding, and the client is registered for certificate-bound access tokens ({{RFC8705}}).

A DPoP proof whose key matches only an input's binding counts as a request for output binding only when the grant or input-type rules say so.

Output binding is required when the grant type's specification, grant profile or local policy requires it.  For JWT assertion grant requests, see [Assertion Binding](#assertion-binding).

Input binding alone does not require output binding ({{Section 5 of RFC9449}}).  Neither does registration for certificate-bound access tokens ({{Section 3.4 of RFC8705}}) or with `dpop_bound_access_tokens` ({{Section 5.2 of RFC9449}}).  With `dpop_bound_access_tokens` set to `true`, the token request still requires a DPoP header.

The AS establishes a key or certificate as the outermost actor's only in the following cases.

*  A validated grant or input already binds the key or certificate to that actor.  This includes a refresh token bound to a key or certificate that the AS established as that actor's when it issued the refresh token.
*  The key or certificate is a confirmation key or certificate in the actor's validated credential.
*  The [authenticated client](#identifier-reconciliation) is that actor and proves possession of the key or certificate in the same request.
*  On the authorization code grant, trusted authorization state identifies the client as the actor.  The code is also bound to the client's key through `dpop_jkt` or a DPoP proof on a pushed authorization request ({{Sections 10 and 10.1 of RFC9449}}), and the redemption request includes proof of possession of that key.
*  On the `refresh_token` grant, trusted grant state identifies the [key or certificate](#token-contents) established by the AS for the recorded outermost actor.  The request includes fresh proof of possession of that key or certificate.
*  A companion profile's method establishes the key.

Except on Token Exchange continuation, which follows [Presenter Transitions](#presenter-transitions), the AS applies the following table after validating any required proof.

| Proposed key or certificate | Binding required | Binding not required |
|---|---|---|
| Proposed and established as the outermost actor's | MUST bind the token to it | MUST bind the token to it |
| Proposed but not established | MUST reject the request with `invalid_request` | Unbound output (below) |
| None proposed | Missing required proof ([proof errors](#proof-errors)) | Unbound output (below) |
{: #binding-by-proposed-key title="Binding by Proposed Key"}

The first row applies even where the grant or proof specification would permit a bearer access token, as {{Section 5 of RFC9449}} does.

Where the table permits unbound output, the AS MAY issue a bearer access token.  For unbound output with `token_type` of `N_A` ({{Section 2.2.1 of RFC8693}}), the AS MUST reject the request with `invalid_request` unless the output's specification expressly permits unbound output ({{token-contents}}).

## Token Contents {#token-contents}

The AS MUST NOT substitute a different subject.  It MUST NOT translate `sub` into another namespace unless local policy establishes that both identifiers refer to the same subject.  The AS vouches for an actor derived from `actor_token`.  The issued token alone does not establish endorsement by the `subject_token` issuer.

The AS MUST NOT rewrite `client_id`, `azp`, or another client identifier to represent delegation.  A JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}).

Issuers MUST NOT copy unrecognized top-level input claims unless designated for unchanged propagation by specification or local policy.  The signature then attests only to presence in the input.  The defining specification governs origin and verification evidence.  For inherited actor members, see {{constructing-the-issued-chain}}.

Delegated JWT access tokens conform to {{RFC9068}} and carry a conforming `act`.  Issued JWT assertion grants MUST conform to {{RFC7523}} and include `jti`.  For ID-JAG issuance, a valid DPoP proof requires a bound ID-JAG; the ID-JAG profile also permits certificate binding and allows unbound issuance when neither DPoP nor mTLS applies ({{Sections 9.11.1.1 and 9.11.2.1 of ID-JAG}}).

When issuing a refresh token alongside a token carrying `act`, the AS MUST record with the grant the chain, known omissions and any omission signal needed on refresh.  For accompanying sender-constrained delegated access tokens, the AS MUST retain trusted state identifying the established outermost actor key or certificate.

# Token Exchange {#token-exchange}

Token Exchange requests to which this profile does not apply follow {{RFC8693}} and local policy.

When [this profile applies](#applicability), the AS follows the [issuance procedure](#issuing-a-delegated-token) and applies any [scope ceiling](#subject-tokens).  It MUST reject the request with `invalid_request` if either input type is unsupported under this section and all companion profiles the AS implements.

The `requested_token_type` is `urn:ietf:params:oauth:token-type:access_token` for access tokens and `urn:ietf:params:oauth:token-type:jwt` for JWT assertion grants unless the grant profile requires another value, such as `urn:ietf:params:oauth:token-type:id-jag`.

For JWT access tokens, the AS applies {{Section 4 of RFC9068}} and checks `nbf` when present under {{RFC7519}}.  It replaces the RS audience test with the [`subject_token`](#jwt-access-token) or [`actor_token`](#jwt-access-token-as-actor-credential) test.  The AS MUST NOT reject the token solely because `aud` omits the AS's token endpoint.  For errors, see {{token-endpoint-errors}}.

The AS MUST reject requests requiring DPoP proofs for two distinct keys with `invalid_request` unless an implemented companion profile defines how to convey and validate both proofs.

## Subject Tokens {#subject-tokens}

| `subject_token` | Establishes | Continuation | Rebind |
|---|---|---|---|
| [JWT assertion grant](#jwt-assertion-grant) | `sub`, top-level `cnf`, `act` | Allowed | Prohibited if bound; otherwise allowed |
| [JWT access token](#jwt-access-token) | `sub`, top-level `cnf`, `act` | Allowed | Allowed; supersedes its binding |
| [ID Token](#id-token) | `sub` only | Prohibited | Allowed; the ID Token has no binding |
| [Refresh token](#refresh-token) | `sub`, recorded chain | Prohibited | Allowed with proof of any applicable binding |
{: title="Subject Token Rules by Type"}

The AS MUST establish each item in the "Establishes" column, when present, from the validated token or, for a refresh token, from its trusted grant state.  [Presenter Transitions](#presenter-transitions) defines continuation and rebind.

The following scope ceilings apply.

JWT assertion grant:
: Its `scope` claim when present, otherwise the scope it would authorize if presented as the authorization grant.

JWT access token:
: The scope it grants.

ID Token:
: The subject's authority under local policy, further limited to the `actor_token`'s scope when that token carries one.

Refresh token:
: The grant's authorized scope unless an applicable specification defines how to determine authority for the requested target, as {{Section 4.3.3 of ID-JAG}} does for ID-JAG issuance.

These scope rules apply unless the request and its input convey authority solely through another mechanism.  Its specification then determines available authority.  The [Delegation Check](#delegation-check) still limits delegated authority.

Issued scope MUST NOT exceed any ceiling the `subject_token` sets.  The AS MUST reject the request with `invalid_scope` in either of the following cases.

*  No scope remains before [actor-based restrictions](#delegation-check).
*  On a [delegated exchange](#presenter-transitions) whose `subject_token` sets a ceiling, the AS completes its evaluation without establishing that the ceiling covers every permission in the issued scope.

Across scope vocabularies, only a local policy mapping establishes such coverage for delegated exchange.

### JWT Assertion Grant {#jwt-assertion-grant}

A JWT assertion grant uses `subject_token_type=urn:ietf:params:oauth:token-type:jwt` or a grant-profile type such as `urn:ietf:params:oauth:token-type:id-jag`.  The AS applies [JWT Assertion Grants](#jwt-assertion-grants), including issuer validation, with the [Token Exchange error codes](#token-endpoint-errors).  The grant profile's rules for JWT assertion grant requests also apply, including on rebind.  For an ID-JAG, the AS applies {{Section 4.4.1 of ID-JAG}}.

### JWT Access Token {#jwt-access-token}

A JWT access token uses `subject_token_type=urn:ietf:params:oauth:token-type:access_token`.  For the issuer-trust check on any chain that the token carries, see {{validating-an-inbound-chain}}.

On a [rebind](#presenter-transitions) that supersedes the token's top-level binding without proof of possession of it, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}) if client authentication is missing or fails.  After authentication succeeds on such a rebind, an audience qualifies for the check below only if trusted configuration identifies the requester as the RS named by that audience or authorizes it to exchange this issuer's tokens for that RS.

For every JWT access token `subject_token`, the AS MUST reject the request with `invalid_request` if the token lacks `sub` or if no `aud` value identifies an audience that local policy allows this requester to use for `subject_token` inputs from this issuer.

### ID Token {#id-token}

An ID Token uses `subject_token_type=urn:ietf:params:oauth:token-type:id_token`.  The AS validates it under {{OpenID.Core}}, treating the authenticated client as the Relying Party for audience validation.  The AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}) if client authentication is missing or fails.  After successful client authentication, the AS MUST reject the request with `invalid_request` if the ID Token carries `act` or if no `aud` value [identifies the client](#identifier-reconciliation).

### Refresh Token {#refresh-token}

A refresh token uses `subject_token_type=urn:ietf:params:oauth:token-type:refresh_token`.  The AS MUST NOT accept another issuer's refresh token or any refresh token as `actor_token`.

The AS MUST validate the token and recover subject, authorized scope and any recorded chain from trusted grant state, including state it integrity-protected within the token.  The recorded chain is the inbound chain for [issuance](#issuing-a-delegated-token).

The AS MUST reject the request with `invalid_request` unless the AS's rules for the refresh token's client binding, sender constraint, rotation and cross-client presentation permit this use by the requester.

## Actor Tokens {#actor-tokens}

The `actor_token_type` is `urn:ietf:params:oauth:token-type:access_token` for JWT access tokens and `urn:ietf:params:oauth:token-type:jwt` for client assertions ({{RFC7523}}).  Companion profiles can reuse the latter.  JWT assertion grants use it or a grant-profile type.  The AS [distinguishes grants from other JWTs](#validating-the-assertion).  A JWT `actor_token` is a client assertion in either of the following cases.

*  It is also the request's `client_assertion`, the request's `client_assertion_type` is `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, and its `sub` equals the authenticating client's `client_id`.
*  Its `iss` and `sub` both equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).

The AS MUST reject the request with `invalid_request` unless exactly one supported credential type applies.

For every `actor_token` type, including one that a companion profile defines, the credential MUST identify the new actor: in its top-level `sub` for a type that this document defines, or as its companion profile specifies.  The AS MUST validate proof required by the type or top-level `cnf` regardless of output binding.  It MUST reject the request with `invalid_request` if any of the following holds.

*  The `actor_token` carries `act`.
*  The subject token carries a chain, policy requires the new actor to match its outermost actor, and [reconciliation](#identifier-reconciliation) fails to establish that match.
*  The credential issuer scopes `sub` by tenant and no validated context identifies the issuer's [tenant namespace](#identifying-the-actor) in which `sub` is unique.

Actors sharing a registration SHOULD each present a credential identifying them individually, such as a JWT access token bound to their own key.  Client assertions identify only the shared client.

### JWT Client Assertion {#jwt-client-assertion}

A client assertion establishes the client as actor.  The AS validates it under {{RFC7523}} and MUST verify all of the following.

*  The assertion's `iss` is a client registered with the AS.
*  The assertion's `sub` equals that client's `client_id`.
*  The client signed with its private key and the signature verifies under its registered public key.
*  Local policy permits that client's assertion as an actor credential.

For one assertion serving as both `client_assertion` and `actor_token`, the AS MAY use the client authentication already performed to derive the actor.  The checks above still apply.  The AS MUST NOT reject the `actor_token` as a replay of the `client_assertion`.

If client authentication fails, including when the assertion also serves as `actor_token`, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).  After successful client authentication, the AS MUST reject the request with `invalid_request` if the `actor_token` fails validation or any check above.

### JWT Access Token as Actor Credential {#jwt-access-token-as-actor-credential}

For a JWT access token without `act`, the AS MUST reject the request with `invalid_request` if any of the following holds.

*  Local policy does not trust the issuer for actor identity.
*  No `aud` value identifies an accepted actor-credential audience.
*  Top-level `cnf` is absent and `sub` does not [identify the authenticated client](#identifier-reconciliation).

### JWT Assertion Grant as Actor Credential {#jwt-assertion-grant-as-actor-credential}

The AS applies [JWT Assertion Grants](#jwt-assertion-grants) and any applicable grant profile's assertion validation rules.  The grant profile's rules for JWT assertion grant requests, including output restrictions, apply only where that profile specifies.  The AS MUST reject the request with `invalid_request` if any of the following holds.

*  Local policy does not trust the issuer for actor identity.
*  The assertion's `sub` does not identify the party that presents the assertion, under its grant profile or, where there is no grant profile or the profile leaves this open, under the AS's agreement with the issuer.
*  Top-level `cnf` is absent and the AS cannot establish that `sub` identifies the requester through [authenticated client matching](#identifier-reconciliation) or a grant-profile method.

Naming the redeemer does not identify that party in `sub`.  ID-JAG identifies the user in `sub` and acting client in `client_id` ({{Section 3.1 of ID-JAG}}), so its `sub` does not identify its presenter.  An assertion used here establishes identity only.  [Delegation](#delegation-check) needs an independent basis.

## "may_act" (Authorized Actor) Claim {#may-act-authorized-actor-claim}

In a validated `subject_token`, `may_act` ({{Section 4.4 of RFC8693}}) MAY satisfy the [Delegation Check](#delegation-check) for an [independently established actor](#identifying-the-actor) only if local policy trusts the `subject_token`'s issuer to assert `may_act` for this subject and the claim's canonical identifier [matches](#identifier-reconciliation) the actor, using any validated tenant context from that token.  Naming the authenticated client does not establish it as the actor.  The AS MUST NOT copy `may_act` into an issued token.

The canonical identifier is (`may_act.iss`, `may_act.sub`).  If `may_act.iss` is absent, the `subject_token`'s `iss` takes its place.  If both are absent, there is no canonical identifier.  For a present but invalid `may_act.iss` (not a StringOrURI), the AS MUST NOT use the claim and MUST NOT fall back to the `subject_token`'s `iss`.

## Presenter Transitions {#presenter-transitions}

A Token Exchange is delegated when it establishes a new actor or carries an inbound chain.

Even if continuation is possible, the AS MUST reject the request with `actor_unauthorized` when all three conditions hold.

*  Local policy requires the client to become a new actor.
*  Any [actor credential](#actor-tokens) that the request presents is valid.
*  No [source of a new actor](#identifying-the-actor) establishes the client as that actor.

For non-delegated exchange, the AS follows {{RFC8693}} and local policy and MUST verify the requester's proof of possession for any top-level `subject_token` binding.

For delegated exchange, the AS MUST apply exactly one of the following transitions [permitted for the input type](#subject-tokens).  It MUST reject the request with `invalid_request` if none applies.  Continuation requires that no new actor was established.

*  Bound continuation.  The `subject_token` has a top-level binding.  The AS MUST verify the requester's proof against it.  Bound output retains that binding.  The AS MAY remove it only if local policy permits removal and grant, request and output rules permit unbound output.
*  Bearer continuation.  The `subject_token` has no top-level binding, and the authenticated requester matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation).  The output is unbound.  If binding is required, or the output's `token_type` is `N_A` and its specification does not explicitly permit an unbound output, the AS MUST reject the request with `invalid_request`.
*  Rebind.  A [source of a new actor](#identifying-the-actor) establishes the new presenter.  All conditions for using that `subject_token` type apply, including refresh token sender constraints.  Where rebind supersedes the binding, no proof from the prior presenter is needed.

   The AS applies [Presenter Binding](#delegated-pop-validation).  For bound output, the AS MUST verify the new presenter's proof under the output mechanism.

   A DPoP proof counts as a request for output binding if the AS establishes its key as the new actor's, even when the proof also proves the `subject_token`'s binding.  A proof matching only that input binding does not count.  The AS constructs the issued chain under [Constructing the Issued Chain](#constructing-the-issued-chain).

After any actor, actor proof or delegation check fails, the AS MUST NOT fall back to non-delegated issuance in any of these cases.

*  The request includes `actor_token` or a companion-defined credential or parameter for establishing a new actor.
*  The request carries an inbound chain.
*  The request requires the client to become a new actor.

# JWT Assertion Grants {#jwt-assertion-grants}

JWT assertion grants are JWT authorization grants ({{RFC7521}}, {{RFC7523}}), such as ID-JAG {{ID-JAG}}.  Where [applicable](#applicability), this section covers redemption of grants carrying `act` and Token Exchange using JWT assertion grants as [`subject_token`](#jwt-assertion-grant) or [`actor_token`](#jwt-assertion-grant-as-actor-credential).

A JWT assertion grant request is an access token request that presents a JWT assertion grant in the `assertion` parameter with one of the following `grant_type` values.

`jwt-bearer`:
: `urn:ietf:params:oauth:grant-type:jwt-bearer` ({{Section 2.1 of RFC7523}}).

`jwt-dpop`:
: `urn:ietf:params:oauth:grant-type:jwt-dpop` for a DPoP-bound grant ({{Section 4.1 of JWT-DPOP-GRANT}}).

Actor claims in client authentication assertions are outside this profile.  [Actor Tokens](#actor-tokens) still applies when the same assertion serves as `actor_token`.

## Validating the Assertion {#validating-the-assertion}

The AS validates each assertion under {{Section 3 of RFC7523}} and any applicable grant profile.  For a new actor or a carried chain, `jti` is REQUIRED in every JWT assertion grant presented.  The AS MUST distinguish grants from other JWTs ({{Section 3.12 of RFC8725}}) under the grant profile or, absent one, its agreement with the issuer.  ID-JAG uses `typ` of `oauth-id-jag+jwt`.

## Delegation in the Assertion {#delegation-in-the-assertion}

When an assertion carries `act`, the AS [validates the chain](#validating-an-inbound-chain) with the assertion as carrier.  For such an assertion, the AS MUST reject the request with `invalid_grant` unless local policy under the AS's agreement with the issuer trusts `iss` to assert this delegation from `sub` to the outermost actor.

The [Delegation Check](#delegation-check) separately evaluates local authorization.  For errors, see {{token-endpoint-errors-by-operation}}.

In a JWT assertion grant request, the AS [carries the chain forward](#identifying-the-actor).  If the assertion lacks top-level `cnf`, the AS MUST reject that request as an input-validation failure unless one of the following holds.

*  The authenticated client matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation).
*  The assertion names that client as an authorized redeemer under its grant profile, as an ID-JAG's `client_id` claim does ({{Section 4.4.1 of ID-JAG}}).

The grant profile's client-binding rules also apply.  Naming a client as a redeemer authorizes it to redeem the grant, not to act as the grant's actor or to continue as the actor in Token Exchange.

The AS MUST reject self-issued delegated grants with `invalid_grant` when trusted issuer and namespace information identifies the issuer as outermost actor.  Equality of `iss` with `act.iss` or `act.sub` alone is insufficient.

An AS that does not accept assertions with prior actors MUST reject one with `invalid_grant` when its actor object contains a nested `act` or when a recognized omission signal shows that prior actors were omitted.

## Assertion Binding {#assertion-binding}

When the grant profile or local policy requires a bound assertion, the AS MUST reject the assertion as an input-validation failure if its top-level `cnf` is absent or lacks the required confirmation method.

For top-level `cnf`, the AS MUST verify proof against the issuer's value using an indicated method that applies to the grant type in use.  It MUST NOT substitute a locally registered key or certificate.  If no method applies, it MUST reject the assertion as an input-validation failure.  See [proof errors](#proof-errors) for missing or mismatched proof.

In a `jwt-dpop` grant request, a DPoP proof that the AS validates against the assertion's `cnf.jkt` also counts as a request for output binding to that key ({{delegated-pop-validation}}).

In a JWT assertion grant request without top-level assertion `cnf`, requesting [output binding](#delegated-pop-validation) makes it required.  The AS then rejects the request with `invalid_request` unless it establishes the proposed key as the outermost actor's.

## Assertion Replay {#assertion-replay}

Issuing a delegated token counts as one delegated use of each assertion presented as authorization grant, `subject_token` or `actor_token`.

Grant profile and local policy govern reuse in [non-delegated exchange](#presenter-transitions).

Assertions are single-use unless the AS validates proof against top-level assertion `cnf`.  Client authentication or output proof alone is insufficient.

Even where {{Section 4.4.4 of ID-JAG}} permits resubmission, the AS MUST reject with `invalid_grant` any further delegated use of a single-use assertion throughout its acceptance window, including clock skew.  The AS identifies the assertion by (`iss`, `jti`) or, when the grant profile scopes `jti` to a validated issuer registration, by that registration and `jti`.  At most one concurrent request obtains a delegated token for that assertion.

Any stricter single-use rule in the grant profile also applies.  Proof alone does not permit repeated redemption.

# Authorization Code and Refresh Token Grants {#authorization-code-and-refresh-token-grants}

## Authorization Code Grant {#authorization-code-grant}

When an [independent delegation basis](#delegation-check) establishes that the client is a distinct actor for the resource owner, the issued token carries that client's [actor pair](#identifying-the-actor) in `act` regardless of requested scope.

A DPoP proof at redemption requests a DPoP-bound access token even when proving code binding ({{Section 10 of RFC9449}}).  Proof first presented there, even with Proof Key for Code Exchange (PKCE), cannot alone [establish the actor's key](#delegated-pop-validation).

## Refresh Token Grant {#refresh-token-grant}

On the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the recorded chain and any recorded omission signal into the refreshed token unchanged, or reject the request.  It MUST NOT omit actors.  Expiry of a token carrying the chain is immaterial.  The check that a carried outermost actor does not identify the issued token's subject ({{constructing-the-issued-chain}}) still applies, as does the [Delegation Check](#delegation-check), with the [refresh denial](#refresh-denials) codes.

A DPoP proof requests a DPoP-bound access token even when proving refresh token binding ({{Section 5 of RFC9449}}).  [Actor key requirements](#delegated-pop-validation) govern delegated token `cnf` independently of the refresh token's client binding.

For recorded state, rechecks and errors, see [Token Contents](#token-contents), [Validating an Inbound Chain](#validating-an-inbound-chain) and [Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation).

# Resource Server Processing {#resource-server-processing}

## Validating a Delegated Request {#validating-a-delegated-request}

The RS uses the following procedure for a JWT access token or an active [introspection response](#token-introspection).  The RS evaluates the request as delegated if any of the following holds.

*  The JWT or response contains `act`.
*  The operation requires delegated access.
*  The RS uses introspection and the response contains `chain_complete`.
*  The RS uses introspection and has trusted token-specific information that the token was issued as delegated.

Otherwise, the RS can serve a non-delegated request even if `actor_profiles_required` lists a profile.

For delegated requests, the RS MUST perform these checks.

1.  Obtain validated claims by either method.

    *  Validate locally under {{Section 4 of RFC9068}}, checking `nbf` when present ({{RFC7519}}).
    *  Use the trusted introspection endpoint's active response to this RS's query ({{Sections 2.2 and 4 of RFC7662}}).

    Verify any sender constraint, including `cnf.jkt` ({{Section 7 of RFC9449}}) and `cnf.x5t#S256` ({{Section 3 of RFC8705}}).  Verify issuer trust for the claims, including the outermost (`act.iss`, `act.sub`) pair when both are valid StringOrURI values.
2.  Reject the token if it lacks `act` or its visible hops exceed the RS's depth limit.  Apply any [complete-chain requirement](#delegation-chains) that the RS's policy sets.

    Where [conformance is required](#applicability), apply [Actor Object](#actor-object) to every visible actor.  Otherwise handle nonconforming `act` by local rules without inferring semantics for absent claims.

    If the operation requires delegated access and the outermost actor lacks the pair from step 1, reject the token unless trusted local rules identify a current actor distinct from the subject.
3.  Reject the token if an outermost actor with the (`act.iss`, `act.sub`) pair from step 1 [identifies the subject](#actor-identity).
4.  If the outermost actor has the pair from step 1 or the operation requires delegated access, establish both of the following.

    *  The subject has authority for the operation.
    *  The current actor may exercise that authority for the subject.

    For the actor check, the RS can use a delegation authorizing the actor for the subject or the token's `scope` if the issuer is trusted to grant it for both together.  When local policy expects `client_id` or `azp` to identify the actor, the actor check includes [Identifier Reconciliation](#identifier-reconciliation).

A DPoP proof alone does not establish a sender constraint for a token without a top-level `cnf`.  When the request uses the DPoP authentication scheme, the RS applies {{Section 7.1 of RFC9449}}.  A token whose `cnf` carries only confirmation methods that the RS does not support fails validation.

An actor denial occurs when the token meets any scope requirements of the operation, the subject has authority for the operation, and the step 4 actor check concludes without establishing that the actor may exercise that authority for the subject.

The following responses apply.

*  For a token that fails step 1, 2, or 3, the RS MUST reject it with HTTP 401 and `invalid_token` ({{Section 3.1 of RFC6750}}), except that a DPoP proof failure follows {{Section 7 of RFC9449}}.
*  If the token lacks a required scope or the subject lacks authority for the operation, the RS rejects the request as it would a non-delegated request.
*  For actor denial, the RS MUST return HTTP 403 with `actor_unauthorized` in the `error` attribute of the applicable `WWW-Authenticate` challenge (Bearer, {{Section 3 of RFC6750}}, or DPoP, {{Section 7.1 of RFC9449}}).

   When local policy requires concealing which authorization check failed, the RS MUST instead respond to an actor denial as it does when the subject lacks authority for the same operation, so that the status code, challenge, and body do not distinguish the two denials.
*  Temporary inability to decide is a server error (HTTP 5xx).  The client can retry.

Outside its trust domain, the RS MUST NOT disclose actor-specific reasons beyond the error code, even in `error_description`.

## Token Introspection {#token-introspection}

This section applies only to active introspection responses; {{Section 2.2 of RFC7662}} governs an inactive response.  An active introspection response for a delegated token contains the following members.

`sub`:
: REQUIRED.  The subject.

`act`:
: REQUIRED.  The [actor object](#actor-object), structured as in the JWT form.

`scope`:
: REQUIRED if the token grants scope.  The granted scope.

`iss`:
: REQUIRED when the AS has a stable issuer identifier.

`cnf`:
: REQUIRED for a sender-constrained token, as {{Section 6.2 of RFC9449}} and {{Section 3.2 of RFC8705}} specify.

`chain_complete`:
: OPTIONAL.  Whether the returned chain is complete.

The AS MUST return the issued chain but MAY filter whole inner objects under local privacy policy.  Filtering preserves the outermost actor and the order and contents of retained actors apart from their nested `act`.

The following rules govern `chain_complete` in the response.

*  For any [known omission](#delegation-chains), including filtering, the AS MUST return `"chain_complete": false`.  If the AS knows the issued chain already omitted actors, it MUST also return any signal that the omission extension defines for introspection.
*  The AS MAY return `"chain_complete": true` only for an established complete issued chain returned in full.
*  In all other cases, the AS MUST omit `chain_complete`.

The RS applies the [validation procedure](#validating-a-delegated-request) to the response.  A known omission leaves the subject and current actor available for authorization, subject to the RS's chain policy.

# Token Endpoint Errors {#token-endpoint-errors}

When this document specifies an error code for a failed check, the AS MUST return that code under {{Section 5.2 of RFC6749}}, subject to the Token Exchange and multiple-failure rules below.  The table covers the grant types profiled here.  Extensions specify their grant-specific errors.

| Operation | Failure | Error |
|---|---|---|
| Any | Required client authentication fails or is missing | `invalid_client` |
| Token Exchange | Invalid or unusable input, including an unusable refresh token | `invalid_request` ({{Section 2.2.2 of RFC8693}}) |
| JWT assertion grant request | Invalid or unusable grant | `invalid_grant` ({{Section 3.1 of RFC7523}}) |
| Authorization code | Invalid, expired or revoked code | `invalid_grant`; other invalid input uses `invalid_request` |
| Refresh | Invalid, expired, revoked or unusable refresh token | `invalid_grant`; other invalid input uses `invalid_request` |
| Any profiled grant | Delegation denied or required delegation unmet | `actor_unauthorized`, subject to the grant exceptions below |
| Token Exchange or delegated issuance, except refresh | A [subject-token scope check](#subject-tokens) fails, or the authority limit alone leaves no requested scope | `invalid_scope`; denial of the relationship uses the delegation error |
| Delegated issuance | Unsupported target or unmet resource profile | `invalid_target` |
| Any | Required proof missing or invalid, or nonce required | See [proof errors](#proof-errors) below |
{: #token-endpoint-errors-by-operation title="Token Endpoint Errors by Operation"}

`actor_unauthorized` is an extension error permitted by {{Section 2.2.2 of RFC8693}}.

Input-validation failures include invalid inputs, failed required identity matches (except `may_act`) and chains that cannot be carried forward.  See [refresh denials](#refresh-denials) for the `refresh_token` grant.

In Token Exchange, assertion errors of `invalid_grant` become `invalid_request`.  For an ID-JAG `subject_token`, the AS returns `invalid_target` if it declines a requested resource that the ID-JAG permits, and `invalid_request` for the other `invalid_grant` or `access_denied` conditions in {{Section 4.4.3 of ID-JAG}}.  In JWT assertion grant requests, that section's `access_denied` stands.

On the `refresh_token` grant, the AS returns `invalid_grant` if any of the following failures means that no refresh can succeed.
{: #refresh-denials}

*  Denied delegation.
*  An unmet delegation requirement.
*  An authority limit that alone excludes all requested scope.
*  A recorded chain that fails a complete-chain requirement.

If a refresh can still succeed, the AS reports these failures as `invalid_scope` or `invalid_target` according to the requested scope or resource.  A refresh token is unusable if an issuer-trust or depth recheck fails, its recorded chain cannot be reproduced, or no refresh can succeed under these rules.

For the assertion presented as the authorization grant, the AS first applies any error explicitly specified by the assertion's profile.  Otherwise, the AS follows the applicable grant and proof specifications ({{Sections 5 and 8 of RFC9449}} for DPoP).
{: #proof-errors}

The following rules apply to proof errors.

*  An AS supporting `jwt-dpop` rejects a DPoP-bound JWT assertion grant presented under `jwt-bearer` with `invalid_grant` regardless of proof ({{Section 5.2 of JWT-DPOP-GRANT}}).
*  In a JWT assertion grant request, a missing proof for a DPoP-bound ID-JAG gives `invalid_grant` ({{Section 9.11.1.2.2 of ID-JAG}}).
*  When {{RFC9449}} requires a nonce, the AS returns `use_dpop_nonce` with the `DPoP-Nonce` header, subject to explicit grant-profile errors.
*  Where no explicit grant-profile error applies, a missing required DPoP proof gives `invalid_dpop_proof`.
*  A valid DPoP proof using the wrong key for a DPoP-bound code or refresh token gives `invalid_dpop_proof` on the respective grant.  Otherwise a valid proof using the wrong input key is an input-validation failure.
*  If binding is required without a specified mechanism and the request uses none of the mechanisms that the AS accepts for binding, the AS returns `invalid_request`.
*  Any other proof failure without a specified error is an input-validation failure.

Unless client authentication has failed, a temporary failure that prevents a decision, such as an unavailable revocation service, gives a server error (HTTP 5xx), and the client can retry the request.  Client authentication failure takes precedence for a client assertion also presented as `actor_token`.  On the `refresh_token` grant, an unusable refresh token takes precedence over an [output-binding error](#binding-by-proposed-key).  Otherwise, the AS follows any applicable error precedence rules.  If none applies, the AS returns the error for any one of the failures it established.

# Metadata {#metadata}

## Authorization Server Metadata {#authorization-server-metadata}

`actor_profiles_supported`:
: OPTIONAL.  AS metadata ({{RFC8414}}) JSON array of [profile URIs](#protected-resource-metadata) for profiles the AS can satisfy under their conditions for delegated issuance.  The array includes any identifier that a listed profile implies, so that a client can compare it with a resource's `actor_profiles_required` without recognizing each identifier.  An omitted parameter makes no claim about support.

`authorization_grant_profiles_supported`:
: OPTIONAL.  The {{ID-JAG}} array in {{RFC8414}} metadata.  An AS processing [JWT assertion grants](#jwt-assertion-grants) carrying `act` under this profile SHOULD include `urn:ietf:params:oauth:grant-profile:actor-profile`.  This advertises processing on applicable paths.  Grant types are advertised separately.

  An AS advertising this identifier MUST list the grant types it accepts for JWT assertion grant requests in `grant_types_supported`.

Metadata does not guarantee acceptance of particular requests or combinations.

## Protected Resource Metadata {#protected-resource-metadata}

`actor_profiles_required`:
: OPTIONAL.  Protected Resource Metadata ({{RFC9728}}) JSON array of profile URIs.  Delegated access requires every listed profile.  An absent or empty array makes no claim.  An RS expecting conformance for delegated requests SHOULD list this profile's identifier, `urn:ietf:params:oauth:actor-profile:base`.

  An RS MAY list profiles required only on some paths.  The AS applies all listed profiles resource-wide to delegated tokens.  Separate resource identifiers allow different requirements ({{Section 3.1 of RFC9728}}).

When an AS knows, from configuration or this metadata, that a resource requires one or more profiles, it MUST reject with `invalid_target` ({{Section 2 of RFC8707}}) a request that would produce a delegated token for that resource unless it establishes that the token satisfies each of them.  When the applicable specifications permit the AS to issue for a subset of the requested resources, this requirement applies to each resource the issued token covers.

An AS cannot establish that a token satisfies a profile whose identifier it does not recognize, so it rejects a request that would produce a delegated token for a resource that lists one.  An opaque access token satisfies this profile when a documented [introspection path](#token-introspection), not inferred from this parameter, provides equivalent actor information.

A profile identifier specification MUST define its URI, qualifying token or introspection evidence, implied profiles and conditions for advertising support.

Example protected resource metadata follows.

~~~json
{
  "resource": "https://api.travel-provider.example",
  "authorization_servers": ["https://as.travel-provider.example"],
  "actor_profiles_required": [
    "urn:ietf:params:oauth:actor-profile:base"
  ]
}
~~~

# Extension Points {#extension-points}

Companion profiles and other extensions MUST preserve the subject, meaning of actor pairs, retained actor order and top-level `cnf` association with the presenter.  They MUST NOT treat `act.iss`, nested `act` or `cnf` as independent evidence of earlier hops.

Extensions defining new actor sources MUST specify applicable requests, actor authentication, derivation of (`act.iss`, `act.sub`) and verification of the new presenter's proof by the AS.

A credential or grant extension MUST define recognition, issuer trust, actor derivation, authority, binding, replay and propagation where applicable.  Extensions defining `subject_token` types MUST specify any scope ceiling and supply the [table row](#subject-tokens), including whether an allowed rebind supersedes the input binding or requires proof of that binding.

An extension defining an input type, such as a `subject_token` type, `actor_token` type or grant type, MUST specify unambiguous recognition by the issuer, including for shared token type URIs ({{Section 3.12 of RFC8725}}).  For bound inputs, the extension MUST specify whether input proof also counts as a request for output binding.

Implementations MUST ignore unrecognized claims, metadata parameters and introspection members unless defined by applicable specification or policy.  Extensions defining top-level claims MUST specify propagation (copy unchanged, recompute or omit) and handling of absence in tokens and introspection responses.  Extensions providing actor evidence MUST define alignment with visible actors, interpretation of partial coverage and effects of omission and filtering.

# Security Considerations

## Forged and Untrusted Actor Claims {#forged-and-untrusted-actor-claims}

An attacker who can inject or forge `act` claims can impersonate any actor and exercise a subject's authority.  Recipients therefore validate the token and trust its issuer before reading actor claims ({{validating-an-inbound-chain}}, {{validating-a-delegated-request}}).  Granting foreign actors local rights without explicit trust extends the reach of a compromised issuer.  A self-issued assertion signature authenticates the assertion without proving the subject delegated to the signer ({{delegation-in-the-assertion}}).

## Confused Deputy and Authorization Bypass

Checking only `sub` lets an unauthorized actor exercise the subject's rights.  A single [unchecked path](#validating-a-delegated-request), including introspection, can bypass actor policy.  Differences between documented and enforced paths can also mislead clients about `actor_profiles_required`.

## Subject Namespace Translation {#subject-namespace-translation}

Trust to translate `sub` into another namespace is separate from trust to sign tokens.  Translation is authoritative only within the translating issuer's trust context.  Upstream equivalence needs evidence such as a trust agreement or identity chaining.

## Presenter Binding Limits {#presenter-binding-limits}

A [named redeemer](#delegation-in-the-assertion) of an unbound assertion can hold a bearer token naming a different actor as presenter.

Rebind of a JWT access token needs no proof from the prior presenter, so a requester holding a leaked bound token can rebind it to an actor that the requester establishes and that is authorized for the subject.  The [requester check](#jwt-access-token) restricts rebind without proof to the audience RS or clients authorized by trusted configuration to exchange for that RS.  It cannot establish the prior presenter's consent.

A [refresh](#refresh-token-grant) without proof of the recorded outermost actor's key can yield a bearer access token when [binding is optional](#binding-by-proposed-key).

A valid proof shows that the presenter can use the bound key, not that only the outermost actor can.  When several actors can use one private key, or can obtain proofs from a signer that does not restrict them to the actor that a token names, any of them holding the token can satisfy its sender constraint.  This profile does not establish exclusive use of a key.  Deployment policy determines whether to require it, for example by giving each actor its own key, as in [Workers That Share a Client Registration](#workers-that-share-a-client-registration), or by using a signer that restricts key use to the actor that the token names.

## Delegation Revocation {#delegation-revocation}

Token Exchange does not generally propagate revocation ({{Section 2.1 of RFC8693}}).  A derived token or refresh grant can outlive an upstream delegation.  See [Delegation Check](#delegation-check) for the recommendation on revoked delegations.

# Privacy Considerations {#privacy-considerations}

A delegation chain can reveal user behavior, enterprise topology, software suppliers, and internal tool composition.  An issuer controls that disclosure through the audiences of its delegated tokens.  Issuers SHOULD include in an actor object they create only the optional information that the token's recipients need.  Inherited actor objects are carried unchanged unless omission is permitted ([Omitting Prior Actors](#omitting-prior-actors)), and introspection can filter inner actors for a particular recipient ([Token Introspection](#token-introspection)).

# IANA Considerations

## OAuth URI Registration {#oauth-uri-registration}

IANA is requested to register the following values in the "OAuth URI" registry:

*  URN: `urn:ietf:params:oauth:grant-profile:actor-profile`
*  Common Name: JWT assertion grant processing under the OAuth Actor Profile
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document
^

*  URN: `urn:ietf:params:oauth:actor-profile:base`
*  Common Name: Delegated token conformance to the OAuth Actor Profile
*  Change Controller: IETF
*  Reference: [Protected Resource Metadata](#protected-resource-metadata) of this document

## OAuth Authorization Server Metadata Registry

IANA is requested to register the following value in the "OAuth Authorization Server Metadata" registry ({{RFC8414}}):

*  Metadata Name: `actor_profiles_supported`
*  Metadata Description: JSON array of profile identifier URIs whose profiles the AS can satisfy in the delegated tokens that it issues
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document

## OAuth Protected Resource Metadata Registry

IANA is requested to register the following value in the "OAuth Protected Resource Metadata" registry ({{RFC9728}}):

*  Metadata Name: `actor_profiles_required`
*  Metadata Description: JSON array of profile identifier URIs, each of which delegated access to the resource requires
*  Change Controller: IETF
*  Reference: [Protected Resource Metadata](#protected-resource-metadata) of this document

## OAuth Extensions Error Registry {#oauth-extensions-error-registry}

IANA is requested to register the following value in the "OAuth Extensions Error Registry" ({{Section 11.4 of RFC6749}}):

*  Error Name: `actor_unauthorized`
*  Error Usage Location: token error response, resource access error response
*  Related Protocol Extension: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Token Endpoint Errors](#token-endpoint-errors) and [Validating a Delegated Request](#validating-a-delegated-request) of this document

## OAuth Token Introspection Response Registry

IANA is requested to register the following value in the "OAuth Token Introspection Response" registry ({{Section 3.1 of RFC7662}}):

*  Name: `chain_complete`
*  Description: Boolean indicating whether the `act` chain in the introspection response is complete
*  Change Controller: IETF
*  Reference: [Token Introspection](#token-introspection) of this document

--- back

# Cross-Domain Delegation Example {#cross-domain-delegation-example}

The examples show only the members relevant to this profile and omit others, such as `exp` and `iat`.  Request parameters are shown one per line without URL encoding, and long lines are wrapped as {{RFC8792}} specifies.  AgentJKT and ToolJKT name the assistant's and the booking tool's keys; `cnf.jkt` carries their thumbprints.

| Party | Identifier |
|-------|------------|
| Alice | `https://idp.enterprise.example/users/alice` |
| Enterprise AS | `https://as.enterprise.example` |
| Travel assistant | `https://agents.enterprise.example/travel-assistant` |
| Travel provider AS | `https://as.travel-provider.example` |
| Booking tool (client) | `booking-tool` |
| Inventory service | `https://inventory.travel-provider.example` |
{: title="Parties in the Cross-Domain Example"}

## ID-JAG from the Enterprise AS {#id-jag-from-the-enterprise-as}

The assistant presents Alice's ID Token as `subject_token`.  The assistant's client assertion serves as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion)), and its DPoP proof is for AgentJKT, the key to which the enterprise AS binds the ID-JAG:

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.enterprise.example
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for AgentJKT>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<Alice's ID Token>
&subject_token_type=urn:ietf:params:oauth:token-type:id_token
&actor_token=<assistant's client assertion>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&client_assertion=<assistant's client assertion>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
&requested_token_type=urn:ietf:params:oauth:token-type:id-jag
&audience=https://as.travel-provider.example
&resource=https://api.travel-provider.example
&scope=booking:create
~~~

The enterprise AS issues the following ID-JAG:

~~~json
{
  "iss": "https://as.enterprise.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "aud": "https://as.travel-provider.example",
  "resource": "https://api.travel-provider.example",
  "client_id": "travel-assistant-client-id",
  "jti": "a1b2c3d4-...",
  "scope": "booking:create",
  "cnf": { "jkt": "NzbLsXh8uDCcd7MN..." },
  "act": {
    "sub": "https://agents.enterprise.example/travel-assistant",
    "iss": "https://as.enterprise.example"
  }
}
~~~

As ID-JAG requires, `client_id` names the assistant's client registration at the travel provider.  `act.sub` is the `sub` of the assistant's client assertion (its `client_id` at the enterprise AS), and `act.iss` is the enterprise AS ([Identifying the Actor](#identifying-the-actor)).

## Access Token for the Booking Tool {#access-token-for-the-booking-tool}

In this example the assistant redeems the ID-JAG with the `jwt-dpop` grant type ({{JWT-DPOP-GRANT}}) and a DPoP proof for AgentJKT, and authenticates with its client registration at the travel provider:

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.travel-provider.example
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for AgentJKT>

grant_type=urn:ietf:params:oauth:grant-type:jwt-dpop
&assertion=<ID-JAG>
&client_assertion=<assistant's client assertion for this AS>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
~~~

Under [JWT Assertion Grants](#jwt-assertion-grants), the travel provider AS carries the chain unchanged into an access token that is still bound to AgentJKT:

~~~json
{
  "iss": "https://as.travel-provider.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "aud": "https://api.travel-provider.example",
  "client_id": "travel-assistant-client-id",
  "jti": "xyz987",
  "scope": "booking:create",
  "cnf": { "jkt": "NzbLsXh8uDCcd7MN..." },
  "act": {
    "sub": "https://agents.enterprise.example/travel-assistant",
    "iss": "https://as.enterprise.example"
  }
}
~~~

The assistant calls the booking tool's API with this token and a DPoP proof for AgentJKT.

## Access Token for the Inventory Service {#access-token-for-the-inventory-service}

The access token names the booking tool's API as its audience and is bound to the assistant's key, AgentJKT.  To call the inventory service, the booking tool needs a token for that service.

The booking tool exchanges the token at the travel provider AS.  It presents its client assertion as both `client_assertion` and `actor_token` and supplies a DPoP proof for its own key, ToolJKT.

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.travel-provider.example
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for ToolJKT>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<access token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<booking tool's client assertion>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&client_assertion=<booking tool's client assertion>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
&requested_token_type=urn:ietf:params:oauth:token-type:access_token
&resource=https://inventory.travel-provider.example
&scope=inventory:check
~~~

The access token's `aud` names the booking tool's API, an audience that the tool may use in a subject token ([JWT Access Token](#jwt-access-token)).

The exchange is a presenter rebind ([Presenter Transitions](#presenter-transitions)).  The AS confirms that the tool may act for Alice, adds it as the outermost actor over the inbound chain, and binds the token to ToolJKT, which the tool's client authentication and DPoP proof establish as its key ([Presenter Binding](#delegated-pop-validation)).

The access token's `booking:create` scope sets the ceiling.  For the inventory service, this AS's policy maps `booking:create` to `inventory:check`, because checking inventory there is within the authority to create a booking ([Subject Tokens](#subject-tokens)):

~~~json
{
  "iss": "https://as.travel-provider.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "aud": "https://inventory.travel-provider.example",
  "client_id": "booking-tool",
  "jti": "inv456",
  "scope": "inventory:check",
  "cnf": { "jkt": "0ZcOCORZNYy9ZhHiZN..." },
  "act": {
    "sub": "booking-tool",
    "iss": "https://as.travel-provider.example",
    "act": {
      "sub": "https://agents.enterprise.example/travel-assistant",
      "iss": "https://as.enterprise.example"
    }
  }
}
~~~

`act.sub` is the tool's `client_id`, and `act.iss` is the AS at which it is registered ([Identifying the Actor](#identifying-the-actor)).  The inventory service authorizes Alice and the booking tool; the assistant is prior-actor context, kept for audit ([Validating an Inbound Chain](#validating-an-inbound-chain)).

# Service-to-Service Delegation Example {#service-to-service-delegation-example}

A billing job runs as a workload, and a report worker acts for it.  Both the subject and the actor are workloads, and the resource authorizes them as a pair.

| Party | Identifier |
|-------|------------|
| Billing job (subject) | `https://workloads.example.com/billing-job` |
| Report worker (actor) | `https://workloads.example.com/report-worker` |
| AS | `https://as.example.com` |
| Reports API | `https://reports.example.com` |
{: title="Parties in the Service-to-Service Example"}

The billing job hands its access token for the Reports API to the report worker.  The worker exchanges it at the AS, presenting its client assertion as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion)), and a DPoP proof for its key, WorkerJKT.  In this presenter rebind, the AS issues a token bound to WorkerJKT:

~~~json
{
  "iss": "https://as.example.com",
  "sub": "https://workloads.example.com/billing-job",
  "aud": "https://reports.example.com",
  "client_id": "https://workloads.example.com/report-worker",
  "jti": "k7m2p9",
  "scope": "reports:generate",
  "cnf": { "jkt": "q3Vb8NrT0xLw5kYh2PcZ..." },
  "act": {
    "sub": "https://workloads.example.com/report-worker",
    "iss": "https://as.example.com"
  }
}
~~~

The Reports API validates the token and the DPoP proof for WorkerJKT.  It then makes both checks of step 4 of [Validating a Delegated Request](#validating-a-delegated-request): the billing job holds `reports:generate`, and local policy lets the report worker exercise it for the billing job.  If that policy names only the billing job, a token in which the same worker acts for another job fails the actor check.  The Reports API rejects that token with `actor_unauthorized`, although the worker's own credentials are valid.

Local policy authorizes the report worker to run a long report job that can outlast the billing job's access token.  The AS therefore also returns a refresh token ({{Section 2.2.1 of RFC8693}}) and records the `act` chain for the grant ([Token Contents](#token-contents)).  The worker is a confidential client, so the refresh token is bound to that client, not to WorkerJKT ({{Section 5 of RFC9449}}).  To refresh, the worker authenticates with a new client assertion and presents a new DPoP proof for WorkerJKT:

~~~
NOTE: '\' line wrapping per RFC 8792

POST /token HTTP/1.1
Host: as.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: <proof for WorkerJKT>

grant_type=refresh_token
&refresh_token=<refresh token>
&client_assertion=<report worker's client assertion>
&client_assertion_type=urn:ietf:params:oauth:\
  client-assertion-type:jwt-bearer
~~~

Client authentication establishes that the requester is the recorded outermost actor, and the DPoP proof shows that it holds WorkerJKT, so the AS binds the refreshed token to that key ([Binding by Proposed Key](#binding-by-proposed-key)).  The AS carries the recorded chain into the refreshed token:

~~~json
{
  "iss": "https://as.example.com",
  "sub": "https://workloads.example.com/billing-job",
  "aud": "https://reports.example.com",
  "client_id": "https://workloads.example.com/report-worker",
  "jti": "q4t8v1",
  "scope": "reports:generate",
  "cnf": { "jkt": "q3Vb8NrT0xLw5kYh2PcZ..." },
  "act": {
    "sub": "https://workloads.example.com/report-worker",
    "iss": "https://as.example.com"
  }
}
~~~

If the grant records that a chain existed but the AS has confirmed that the referenced chain record is lost, the AS rejects the refresh rather than issue a token without `act`:

~~~
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{
  "error": "invalid_grant"
}
~~~

## Workers That Share a Client Registration {#workers-that-share-a-client-registration}

In a variation of this flow, two report workers run under one client registration, `report-service`, and each authenticates as that client.  Each worker presents as `actor_token` a JWT access token that `https://idp.example.com` issued to it, addressed to the AS and bound to the worker's own key ([JWT Access Token as Actor Credential](#jwt-access-token-as-actor-credential)), and sends a DPoP proof for that key.  The Reports API's policy lets only worker A act for the billing job:

| Claim or outcome | Worker A | Worker B |
|---|---|---|
| `client_id` | `report-service` | `report-service` |
| `act.iss` | `https://idp.example.com` | `https://idp.example.com` |
| `act.sub` | `worker-a` | `worker-b` |
| `cnf.jkt` | WorkerAJKT | WorkerBJKT |
| Reports API | Accepts | HTTP 403, `actor_unauthorized` |
{: title="Workers Sharing a Client Registration"}

Had each worker presented the shared client's assertion as `actor_token`, both tokens would carry the same (`act.iss`, `act.sub`), and the Reports API could not tell the workers apart ([Actor Tokens](#actor-tokens)).

# Open Questions for the Working Group {#open-questions-for-the-working-group}

[[ To be removed from the final specification ]]

1.  Should a companion profile standardize JWT assertions of complete history or a signal for omitted history?  The base requires [preservation at reissuance](#omitting-prior-actors); [introspection](#token-introspection) can signal completeness or filtering.
2.  Should a client use `urn:ietf:params:oauth:token-type:jwt` for another issuer's JWT access token in [Token Exchange](#token-exchange)?  The draft uses `urn:ietf:params:oauth:token-type:access_token` in both roles ({{Section 3 of RFC8693}}).
3.  Do deployments need two DPoP proofs in one exchange for a client-bound refresh token and a workload-bound JWT assertion grant as `actor_token`?  Should the base support that case?

# Acknowledgments
{:numbered="false"}

The author thanks the OAuth Working Group for the specifications on which this profile builds.

# Document History
{:numbered="false"}

[[ To be removed from the final specification ]]

-03

* Narrowed the base to actor representation, chain propagation, presenter binding, and resource server validation, and left multi-target Token Exchange requests to the underlying specifications.
* Removed the Transaction Token and Transaction Token Service rules, workload credentials, `sub_profile`, and `entity_profiles_supported`.
* Rewrote the processing as one issuance procedure for every grant, with each grant section defining only its inputs, and removed the deployment and capability-signaling guidance.
* Applied the profile only where it is required or elected, and only to inputs that have a validation profile.
* Rejected an actor that identifies the subject, and made client-based actor identifiers stable, unique across tenants, and valid as `act.sub`.
* Bound tokens only to a key established as the actor's, including on refresh from retained grant state, and required binding when it is requested and established.
* Gave each subject token type its continuation, rebind, and scope-ceiling rules, with the grant's authorized scope as a refresh token's default ceiling.
* Removed the `may_act` path: in Token Exchange, only an `actor_token` or a companion-defined source establishes a new actor, and `may_act` can only authorize it.
* Accepted a JWT assertion grant as an `actor_token` when its `sub` identifies the party that presents it, and counted an assertion's delegated uses across input roles.
* Limited rebind of a sender-constrained JWT access token without proof of its binding to the resource servers in its `aud` and the clients authorized to exchange tokens for them.
* Limited a delegated token's authority to what the outermost actor may exercise for the subject.
* Added a redeemer check for unbound assertion grants and a proof requirement for bound ones, and separated issuer authority from local actor policy.
* Rejected self-issued delegated assertion grants.
* Limited the profile's `jti` requirement for incoming assertions and its replay restriction to delegated uses.
* Permitted prior-actor omission only under an omission extension, required positive evidence of chain completeness, treated a recorded refresh chain as grant state, and left total-depth enforcement and the coverage of prior-hop revocation checks to deployment or profile policy.
* Required the resource server to authorize the subject and outermost actor for delegated access, left ordinary scope and subject denials to the resource's existing rules, left the content of an inactive introspection response to {{RFC7662}}, and let the resource server conceal an actor denial as a subject denial.
* Gave more rejections an error code, including `invalid_dpop_proof` for a valid DPoP proof whose key does not match a DPoP-bound authorization code or refresh token, kept error precedence only where it changes the client's remedy, and specified how client-authentication failures and temporary failures affect error selection.
* Replaced the `actor_profile_required` boolean with `actor_profiles_required`, an array of required profile identifiers, replaced `actor_profile_token_exchange` with `actor_profiles_supported`, which lists the profiles an AS can satisfy, registered `urn:ietf:params:oauth:actor-profile:base` for this profile, and let an opaque access token with equivalent introspection satisfy it.
* Widened the companion extension points into shared requirements, and allowed copying an unrecognized claim into an issued token only under a defined propagation rule.

-02

* Added Omitting Prior Actors: chains stay complete by default, and a profile or trust agreement can permit omitting inner actors, never the outermost actor or `act`.
* Consolidated processing: one table for the issued `act`, one presenter-transition table, Common Issuance Rules, one resource server procedure, and a four-step Token Exchange procedure.
* Cited ID-JAG -06 and, as a normative reference, the JWT-DPoP grant draft for `jwt-dpop` redemption and its errors.
* Rejected any refresh token issued by another AS as a Token Exchange input and prohibited rebind of DPoP- or mTLS-bound assertion grants, confirmed the actor's authorization on every rebind, limited output binding in a JWT assertion grant request with an unbound assertion to the outermost actor's key, and prevented bearer fallback when the recipient cannot validate the token's confirmation method.
* Added requester checks on JWT access token and Transaction Token `subject_token`s and an accepted `aud` on a JWT access token `actor_token`, and classified self-issued grants from trusted issuer and namespace information.
* Defined when profile conformance is required, required `act` on an authorization code token issued under an independent delegation basis, and stated resource server actor authorization as one conditional requirement.
* Pinned error precedence and `invalid_target` for an unmet `actor_profile_required`, and consumed a grant's (`iss`, `jti`) only when a token is issued.
* Made `sub_profile` optional, and added companion-profile extension points for token types and sources of a new actor.
* Removed migration and token-lifetime guidance, made other operational and most privacy guidance descriptive, moved the full examples to the repository, and added concise examples.

-01

* Restructured the text so that each rule has one home and dependencies are cited rather than restated, with tables for claim roles, token types, and error mappings and one processing algorithm for Token Exchange inputs, and removed the Conformance section.
* Revised the Introduction to state what Token Exchange leaves open and the ID-JAG extension point this profile fills, and added hop and visible-hop terminology.
* Reworked continuation and rebind, rejected delegated requests that fit neither, issued without `act` for requests that are not delegated, and kept a refresh token's recorded chain on Token Exchange and on the `refresh_token` grant.
* Kept nested `act` informational for access control, per {{Section 4.1 of RFC8693}}.
* Tied grant replay protection to an enforced grant-level sender constraint and the (`iss`, `jti`) pair, and required `jti` in assertion grants.
* Aligned error codes with {{Section 2.2.2 of RFC8693}} and {{Section 3.1 of RFC7523}}, with `actor_unauthorized` for actor-policy denials.
* Set an ID-JAG's `aud` to the Resource Authorization Server's issuer identifier, capped the scope issued from an assertion-grant `subject_token`, and required an ID Token's `aud` to match the authenticated client.
* Required resource servers to identify the outermost actor by its (`act.iss`, `act.sub`) pair, to require `iss` on every visible actor object when conformance is required, and to enforce the depth limit.
* Removed BCP 14 keywords from guidance no other party can observe, made {{RFC6749}}, {{RFC7800}}, {{OpenID.Core}}, and {{ID-JAG}} normative, and aligned the examples on one travel scenario.

-00

* Initial version.
