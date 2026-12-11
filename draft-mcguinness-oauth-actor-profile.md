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

This document defines a common representation of delegated actors in OAuth JSON Web Token (JWT) assertion grants and JWT access tokens.  It profiles the `act` claim defined by OAuth 2.0 Token Exchange and requires issuer-scoped actor identifiers.  It specifies how an actor is established and authorized, how the delegation chain propagates through Token Exchange, JWT assertion grants, and refresh, and how a sender-constrained token is bound to the outermost actor's key or certificate.  It also specifies how resource servers validate delegated requests.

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
{: #travel-act-chain title="Delegation Chain in the Inventory Access Token"}

The inventory service checks that Alice may check inventory and that the booking tool may do so for her.

{{RFC8693}} leaves open how an issuer establishes an actor from a credential, preserves that identity across token types, and binds the resulting token to the presenter.  Deployments also need a way to advertise support for those rules.

This document defines:

*  Issuer-scoped actor identifiers.
*  Rules for validating, extending, and preserving actor information when tokens are exchanged or reissued.
*  Presenter continuation and rebind rules for sender-constrained tokens, including upgrades from bearer tokens.
*  Resource server authorization of the subject and the outermost actor, identified by (`act.iss`, `act.sub`), and metadata for advertising profile support.
*  Extension points for companion profiles that provide additional delegation evidence.

This profile applies to human, service, workload, and AI agent delegation.  The requirements of the underlying specifications, including {{RFC8693}}, {{RFC9068}}, and {{RFC9449}}, continue to apply unless this document states otherwise.

[Cross-Domain Delegation Example](#appendix-cross-domain) gives the requests for the travel-booking flow, and [Service-to-Service Delegation Example](#appendix-service-to-service) gives a shorter flow with a resource server decision and a refresh.

## Related Work

Identity Chaining {{I-D.ietf-oauth-identity-chaining}} propagates subject identity across trust domains and can be combined with this profile's actor representation.  ID-JAG {{ID-JAG}} permits `actor_token` inputs but leaves their processing, and whether the issued grant carries `act`, to future profiles or extensions; this document is one such profile.

# Conventions and Definitions {#conventions}

{::boilerplate bcp14-tagged}

This document uses the OAuth terminology defined in {{RFC6749}} and {{RFC8693}}.  AS and RS denote authorization server and resource server.

Actor:
: A party acting for the subject.  A delegated token's top-level `act` object identifies the current actor, also called the outermost actor, and nested `act` objects identify prior actors.

Subject:
: The principal whose authorization is exercised, identified by the token's `sub` claim.

Presenter:
: The party designated to present a token: for a delegated token, the outermost actor.  A sender constraint lets a recipient verify that the presenting party holds the presenter's key; a bearer token does not identify its holder.  A Token Exchange requester can differ from the `subject_token`'s presenter.

Continuation:
: A Token Exchange that carries an inbound chain forward and establishes no new actor, so that the issued token keeps the `subject_token`'s presenter ([Presenter Transitions](#token-exchange-presenter-model)).

Rebind:
: A Token Exchange that establishes a new actor as the issued token's presenter ([Presenter Transitions](#token-exchange-presenter-model)).  The new actor can have the same (`act.iss`, `act.sub`) as the inbound outermost actor.

Delegated-Access Requirement:
: A resource policy that permits a request on a path or for an operation only when the RS establishes that a distinct actor is authorized to act for the subject.

Grant Profile:
: A specification that defines how a JWT assertion grant is issued and redeemed, such as ID-JAG {{ID-JAG}}.

Omission Marking:
: An indication that an issuer omitted inner actor objects ([Omitting Prior Actors](#omit-prior-actors)).

Examples are illustrative and can omit claims, parameters, or validation steps unrelated to this profile.  This document names nested claims by dot path: `act.sub` is the `sub` member of the `act` object.

# Applicability {#applicability}

Conformance to this profile is required for a token or assertion on a path where the applicable grant profile or local policy requires it, and for a delegated token addressed to a resource that requires it ([Protected Resource Metadata](#protected-resource-metadata)).

An issuer can also elect the profile from its configuration, for example for a grant profile, an endpoint, or a resource, before it validates the request.  This profile applies to a request when conformance is required for it or the issuer elects the profile.  Otherwise, the issuer processes the request under the applicable grant and token specifications, even if an input carries `act`, with or without `iss` ({{Section 4.1 of RFC8693}}).  For a request that would produce a delegated token, an AS applies each resource's required profiles as [Protected Resource Metadata](#protected-resource-metadata) specifies, whether or not they include this profile.

This document covers the following credentials; companion profiles can add others ([Extension Points](#companion-profile-extensibility)).  An AS need not support every combination, and opaque access tokens as Token Exchange inputs are outside the interoperable scope of this document.

| Role | Credentials |
|------|-------------|
| Token Exchange [`subject_token`](#subject-token-rules) | JWT assertion grant, JWT access token, ID Token, refresh token |
| Token Exchange [`actor_token`](#actor-tokens) | [JWT client assertion](#jwt-client-assertion-as-actor-token), [JWT access token](#jwt-access-token-as-actor-token) without `act`, [JWT assertion grant](#jwt-assertion-grant-as-actor-token) without `act` |
| Issued token | JWT assertion grant, JWT access token |
{: title="Credentials Covered by This Document"}

[[ Note to the working group: Should the issued-token row list opaque access tokens that satisfy this profile through documented introspection, as Protected Resource Metadata permits? ]]

# Actor Representation {#actor-profile}

## Actor Object {#actor-object-structure}

A conforming actor object is the JSON object value of an `act` claim with the following members:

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
: REQUIRED.  The issuer or namespace in which `act.sub` was assigned or asserted.  `act.iss` MUST identify that context for every identifier scheme.  Implementations MUST NOT interpret `act.iss` as the issuer of the current token or credential, or as a record of which hop added the actor; these can coincide, but their roles differ.

`act`:
: OPTIONAL.  The actor object of the next prior actor.  An actor object conforms to this profile only when every actor object nested within it also conforms.

Issuers and recipients MUST ignore unrecognized members of an actor object unless another specification or local policy defines them.  Extension members identify or describe the actor ({{Section 4.1 of RFC8693}}), and their names follow the claim-name rules of {{Section 4 of RFC7519}}.  A recipient whose policy depends on an extension member MUST NOT treat that member's absence, or an unrecognized value, as satisfying the policy.

A per-actor confirmation member such as `act.cnf` is extension data with no proof-of-possession semantics under this profile, and an inherited one can differ from the token's top-level `cnf` claim.

An actor object without `iss` conforms to {{RFC8693}} but not to this profile.  Implementations MUST NOT infer semantics for its absent claims.  A recipient MUST reject a token or assertion that carries one when conformance is required for it ([Applicability](#applicability)), or when the recipient is an issuer that elects or is required to issue a conforming token.

## Actor Identity {#profile-invariants}

The claims of a delegated token have these roles:

| Claim | Role |
|-------|------|
| Top-level `sub` | The subject |
| Outermost (`act.iss`, `act.sub`) | The current actor's identifier |
| Inner `act` objects | Prior actors, most recent first |
| `client_id`, `azp` | The OAuth client |
| Top-level `cnf` | The current presenter's key or certificate |
{: title="Roles of Delegation Claims"}

The (`act.iss`, `act.sub`) pair is the actor's canonical identifier.  An actor identifier SHOULD remain stable across rotation of its presenter key.  An identifier change alone neither invalidates previously issued tokens nor transfers delegations or policy entries keyed to the old identifier.  A deployment that intends them to apply to the new identifier must establish that association explicitly.

An outermost actor identifies the subject in either of these cases:

*  its pair exactly equals the token's (`iss`, `sub`); or
*  [Identifier Reconciliation](#identifier-reconciliation) establishes that the actor and the subject identify the same entity.

A token whose outermost actor identifies the subject cannot represent delegation.

A recipient MUST NOT infer delegation from `client_id`, `azp`, or other client identity alone.  When `act` is present, an implementation MUST NOT substitute `client_id`, `azp`, or another client-identity signal for it.

## Identifier Reconciliation {#identifier-reconciliation}

Using any validated tenant context, two identifiers identify the same entity in either of these cases:

*  they are equal, and trusted context establishes that the same authority assigned both in one namespace in which they are unique; or
*  configured mapping rules establish that they identify the same entity.

String similarity and shared naming patterns satisfy neither condition.  If neither condition holds, an implementation MUST treat the identifiers as distinct and MUST reject a request or token whose processing requires them to identify the same entity.

## Delegation Chains {#delegation-chains}

Delegation chains MUST use nested `act` objects ({{Section 4.1 of RFC8693}}).  Each object is one hop, and depth is the hop count.  A token carries one linear chain; concurrent delegations use separate tokens.  In a complete chain, the innermost actor is the first actor that the subject authorized.  The inbound chain is an inbound token's entire `act` structure.

[[ Note to the working group: The [Delegation Check](#delegation-check) accepts a policy rule as an independent delegation basis.  Can a chain be complete when a policy rule alone authorized its first actor to act for the subject?  If so, should the definition say "the first actor authorized to act for the subject"? ]]

Visible hops are those that a recipient receives after any omission ([Omitting Prior Actors](#omit-prior-actors)) or introspection filtering.  A known omission means that at least one prior actor is known to be absent from the delivered chain.  A party knows this when it omits or filters an actor itself, or learns of an omission from trusted information, including a recognized omission marking or `chain_complete: false`.  A known omission takes precedence over a general guarantee of completeness.  Only the following establish a chain as complete:

*  a trusted positive assertion, such as `chain_complete: true` in an introspection response ([Token Introspection](#token-introspection)) or an assertion that an applicable profile or trust agreement defines; or
*  a profile or trust agreement whose guarantee covers the chain as delivered to the recipient, including any introspection filtering.

A recipient MUST NOT otherwise treat a chain as complete: an issuer that carries every actor it receives can still have received an incomplete chain, so neither a chain's shape nor the absence of an omission marking shows completeness.

Implementations MUST set and enforce a local maximum on visible hops (the depth limit), and can also require a complete chain.  [Validating an Inbound Chain](#validate-inbound-chain) says which of these policies apply to a chain that the AS recorded for a refresh token it issued.  A chain passes:

*  the depth limit when its visible hops are within it, even when the chain is known to be incomplete; and
*  a complete-chain requirement only when it is established as complete.

An implementation MUST reject a chain that fails any of these policies that it applies.

Depth 1 is the interoperable minimum.  On a path configured to extend an inherited chain, an issuer MUST NOT reject an otherwise permitted extension from visible depth 1 to visible depth 2 solely because of the depth limit.  On a path configured to accept nested chains, a recipient MUST NOT reject an otherwise valid chain of visible depth 2 solely because of the depth limit.

## Omitting Prior Actors {#omit-prior-actors}

By default, an issuer that carries a chain forward or extends it includes all of it or rejects the request.  Except on the `refresh_token` grant, which never omits actors ([Refresh Token Grant](#refresh-token-grant)), an issuer MAY omit inner actor objects only when both of the following hold:

*  a profile or trust agreement permits it; and
*  that profile or agreement binds every party that relies on the issuer's chains, including recipients of derived tokens, to recognize the omission and carry its marking forward.

A party that implements only this document cannot recognize the marking.

If either condition above fails for a known omission, the issuer MUST reject a request to carry forward, extend, or refresh that chain.  The grant type determines the error ([Token Endpoint Errors by Operation](#iv-errors)).  These issuance rules also apply in Token Exchange with a refresh token as `subject_token`.

An issuer that omits actors:

*  MUST first validate the inbound chain and construct the issued chain ([Issuing a Delegated Token](#issuance)), including the depth checks;
*  MUST omit only whole inner actor objects, keeping the rest in order and unchanged apart from their nested `act`;
*  MUST NOT omit the outermost actor object or the `act` claim; and
*  MUST mark the omission in the issued token as the permitting profile or trust agreement defines.

The permitting profile or agreement also defines how recipients process a chain marked incomplete.

[[ Note to the working group: Should this profile define a top-level JWT claim, `chain_complete`, that an issuer can set to `true` when it has established that the token contains the complete delegation chain?  The claim would take only the value `true`, and its absence would make no assertion.  Separately, should an issuer be permitted to omit prior actors without a marking recipients can detect?  The current rules require a marking at issuance and `chain_complete: false` in an introspection response when the AS filters actors or knows the chain omits actors. ]]

# Issuing a Delegated Token {#issuance}

This section applies to every token that an AS issues under this profile.

The AS MUST perform the following steps:

1.  Validate the inputs under the applicable grant and input-type rules ([Token Exchange](#token-exchange-processing), [JWT Assertion Grants](#jwt-assertion-grants), [Authorization Code and Refresh Token Grants](#delegated-token-issuance)) and any inbound chain ([Validating an Inbound Chain](#validate-inbound-chain)).
2.  Determine whether the request establishes a new actor, carries a chain forward, or does neither ([Identifying the Actor](#identifying-actor)).
3.  Check that the actor may act for the subject, and limit the token's authority accordingly ([Delegation Check](#delegation-check)).
4.  Construct the issued `act` claim ([Constructing the Issued Chain](#determine-output-chain)).
5.  Bind the token to the outermost actor's key where binding applies ([Presenter Binding](#delegated-pop-validation)).
6.  Issue the token ([Token Contents](#common-issuance)).

When the request neither establishes a new actor nor carries a chain, the AS rejects it if delegation is required ([Delegation Check](#delegation-check)).  Otherwise, the AS applies the grant rules and this profile's rules for non-delegated requests ([Token Exchange](#token-exchange-processing)).

The AS MUST validate an input before relying on its claims, and MUST complete every check before issuing a token.  When several checks fail, [Token Endpoint Errors](#actor-profile-error-responses) determines which errors the AS can return.

## Validating an Inbound Chain {#validate-inbound-chain}

An input that carries `act` is a carrier token.  The AS MUST reject an `act` claim in a `subject_token` or JWT assertion grant as an input-validation failure unless the AS implements a validation profile for that input type, in this document or a companion profile.  Recognizing the input's token type URI is not enough.

Before reading any actor claim, the AS MUST validate the carrier token under the rules for its type.  It MUST then reject the input as an input-validation failure if any of the following holds:

*  A visible actor object fails the structural requirements in [Actor Object](#actor-object-structure).
*  Local policy does not trust the carrier token's issuer to assert the outermost (`act.iss`, `act.sub`) pair.
*  The outermost actor identifies the subject ([Actor Identity](#profile-invariants)).
*  The chain fails the AS's depth limit, or a complete-chain requirement that the AS applies ([Delegation Chains](#delegation-chains)).

For a chain that the AS recorded for a refresh token it issued, validating the refresh token validates the chain.  Any complete-chain requirement still applies, but the AS does not repeat the other checks above.  Local policy decides whether the AS rechecks its trust in the issuer that asserted the recorded outermost (`act.iss`, `act.sub`) pair, and whether it rechecks the chain against its current depth limit.

A failed recheck makes the refresh token unusable ([Token Endpoint Errors by Operation](#iv-errors)).  A temporary failure that prevents a recheck is a server error ([Token Endpoint Errors](#actor-profile-error-responses)).

Inner actor objects are prior-actor context, kept for audit and downstream use; the carrier token's signature is their only endorsement.  The AS MAY rely on the validated carrier token, and on its trust in that token's issuer, instead of validating each prior hop.  The AS MUST NOT treat prior-actor context as independently authenticated.  As {{Section 4.1 of RFC8693}} specifies, inner actor objects are informational only: no AS or RS uses them in an access-control decision, including scope determination.  Structural rules, such as the depth limit and any local limit on repeated identifiers, still apply to every actor object.

## Identifying the Actor {#identifying-actor}

Only the following establish a new actor:

*  in Token Exchange, a validated actor credential presented as `actor_token` ([Actor Tokens](#actor-tokens));
*  on the authorization code grant, the client, when an independent delegation basis ([Delegation Check](#delegation-check)) establishes it as a distinct actor ([Authorization Code Grant](#authorization-code-grant)); or
*  a source that a companion profile defines ([Extension Points](#companion-profile-extensibility)).

The following carry the inbound chain forward and establish no new actor:

*  Token Exchange presenter continuation ([Presenter Transitions](#token-exchange-presenter-model));
*  a JWT assertion grant request in which the assertion carries `act` ([Delegation in the Assertion](#grant-delegation));
*  the `refresh_token` grant ([Refresh Token Grant](#refresh-token-grant)); and
*  a grant type whose companion profile says so.

When a request neither establishes a new actor nor carries a chain, the AS MUST NOT include `act`.  The AS MUST NOT treat a request as delegated, or make the OAuth client the actor, solely because `sub` differs from `client_id` or because no actor credential is present.

The AS MUST derive the (`act.iss`, `act.sub`) of a new actor from its source as follows:

*  The client, whether established by a JWT client assertion or a delegation basis: `act.sub` is its `client_id`, and `act.iss` is the registering AS's issuer identifier, unless the client-namespace rules below require a different identifier.
*  A JWT access token or a JWT assertion grant: `act.sub` is its `sub`, and `act.iss` is its `iss`.
*  A source that a companion profile defines: both values are as that profile specifies.

When an actor credential's issuer scopes `sub` by tenant, `act.sub` is the credential's `sub`.  For `act.iss`, the AS uses validated tenant context to select a stable identifier for that issuer's tenant namespace, such as a tenant-specific issuer identifier that the credential's issuer defines ([Actor Tokens](#actor-tokens)).

A pair derived from a `client_id` MUST identify one actor across every tenant that the AS serves.  For a client that meets either condition below, the AS uses a stable identifier of its client namespace as `act.iss` in every pair derived from that client's `client_id`, not only in a pair that would collide:

*  the AS's client identifiers are unique only within a tenant, in which case the namespace is that tenant's; or
*  a pair using the AS's issuer identifier could equal the (`iss`, `sub`) of a different entity in a token that the AS issues.

When a request requires the client as actor, the AS MUST reject it with `actor_unauthorized` if the AS lacks a client-namespace identifier that the rules above require, or if the client's `client_id` is not a valid StringOrURI ({{Section 2 of RFC7519}}).  A pair derived from a client's `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).

The AS compares each newly established actor with the subject established by the input.  The actor identifies that subject in either of the following cases:

*  its (`act.iss`, `act.sub`) equals the (`iss`, `sub`) of the input that establishes the subject, in a namespace in which that pair is unique; or
*  [Identifier Reconciliation](#identifier-reconciliation) establishes that the actor and the subject identify the same entity.

When a new actor identifies the subject, the AS MUST reject the request as an input-validation failure rather than issue a token with or without `act`.

## Delegation Check {#delegation-check}

The check depends on what the request does with the actor ([Identifying the Actor](#identifying-actor)):

*  When the request establishes a new actor, the AS MUST confirm under local policy that the actor is authorized to act for the subject.
*  When the request carries a chain forward, the AS SHOULD evaluate the preserved relationship.

The AS MUST reject the request if local policy prohibits the relationship or a required check does not establish it.

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  A policy rule can cover a class of acting parties.  Outside Token Exchange, a client registration MAY serve as a basis only if it identifies one acting entity and the AS can derive the actor's identifier from the registration alone.  In Token Exchange, a basis authorizes an actor only after a source of a new actor has established that actor.

When the AS knows that policy requires delegation for a client and operation (a delegation requirement), it MUST enforce that requirement on every grant type the policy covers.  The AS rejects a request that fails the requirement, including an otherwise valid JWT assertion grant without `act`.

The applicable grant and input-type rules determine the authority available for the issued token.  The AS MUST limit a delegated token's authority to what the outermost actor is authorized to exercise for the subject.  A new actor or presenter key does not expand the grant's authority.

An AS with authoritative knowledge that a delegation has been revoked SHOULD refuse to issue a token that relies on it, wherever the delegation sits in the chain, including on continuation and refresh.

[Token Endpoint Errors by Operation](#iv-errors) gives the errors for a delegation denial and for a scope restriction, including on refresh, and the `access_denied` exception for an end-user or client denial when the client presents an ID-JAG as the authorization grant.

## Constructing the Issued Chain {#determine-output-chain}

When the request carries an inbound chain forward, or establishes a new actor whose (`act.iss`, `act.sub`) exactly equals the inbound outermost actor's, the AS MUST issue the inbound chain as the `act` claim.  For any other new actor, including one that matches the inbound outermost actor only through a local mapping, the AS MUST add a new outermost actor object, with any inbound chain nested beneath it.

The AS MUST carry every inherited actor object and member unchanged, except as [Omitting Prior Actors](#omit-prior-actors) permits.  A chain, object, or member is unchanged when its parsed JSON value equals the original's, including every nested actor object and extension member; member order and whitespace can differ.

The AS MUST NOT give a new outermost actor object a pair equal to the issued token's (`iss`, `sub`) when the two pairs identify different entities.  When the actor's source supplies no namespace that distinguishes the actor, the AS rejects the request with `actor_unauthorized`.

If adding a new outermost actor would make the issued chain fail the AS's depth limit ([Delegation Chains](#delegation-chains)), the AS MUST reject the request with `invalid_request` rather than truncate the chain.

The AS MUST reject the request as an input-validation failure ([Token Endpoint Errors by Operation](#iv-errors)) if it cannot produce the required chain for any other reason, including when a carried outermost actor would identify the issued token's subject.  This can happen, for example, when the AS translates `sub` or issues under a different `iss`.

## Presenter Binding {#delegated-pop-validation}

In a delegated token, the top-level `cnf` claim ({{RFC7800}}) identifies the outermost actor's key or certificate.  With DPoP or mTLS, `cnf.jkt` or `cnf.x5t#S256`, respectively, MUST identify it.  A recipient MUST NOT treat a token that carries a top-level `cnf` claim as a bearer token solely because the recipient does not support the confirmation method.

A proof of possession shows that the requester holds a key, not whose key it is.  The AS MUST NOT bind a delegated token to a key or certificate that it has not established as the outermost actor's.  The proposed key is the key or certificate requested for the output.

A request asks for a sender-constrained token in any of these ways:

*  it carries a DPoP proof ({{RFC9449}});
*  it carries a proof under a mechanism that a deployment or companion profile defines for the output; or
*  no proof selects an output binding, and the client is registered for certificate-bound access tokens ({{RFC8705}}).

A DPoP proof whose key matches only an input's binding asks for binding only where the rules for that grant or input type say so.

Binding is required when the grant, a grant profile, or local policy requires it, as when a JWT assertion grant request asks for binding and the assertion has no top-level `cnf` ([Binding](#grant-binding)).  Registration for certificate-bound access tokens ({{Section 3.4 of RFC8705}}) or with `dpop_bound_access_tokens` ({{Section 5.2 of RFC9449}}) does not by itself require output binding.  With `dpop_bound_access_tokens` set to `true`, the token request still requires a DPoP header.

The AS establishes a key or certificate as the outermost actor's only from one of the following:

*  a validated input or grant that already binds it to that actor, including a refresh token bound to a key or certificate that the AS established as that actor's when it issued the refresh token;
*  a confirmation key or certificate in the actor's validated credential;
*  authentication of a client that is that actor under [Identifier Reconciliation](#identifier-reconciliation), for a key or certificate that the client proves possession of in the same request;
*  on the authorization code grant, trusted authorization state that identifies the client as the actor, together with a code bound to the client's key through `dpop_jkt` or a DPoP proof on a pushed authorization request ({{Sections 10 and 10.1 of RFC9449}}), and a redemption proof for that key;
*  on the `refresh_token` grant, trusted grant state that identifies it as the key or certificate that the AS established for the recorded outermost actor ([Token Contents](#common-issuance)), together with fresh proof of possession of it in the refresh request; or
*  a method that a companion profile defines.

Except on Token Exchange continuation, which follows [Presenter Transitions](#token-exchange-presenter-model), the AS applies the following table after validating any required proof.  Under the table, the AS binds the token to a proposed key or certificate that it establishes as the outermost actor's; otherwise, the outcome depends on whether binding is required:

| Proposed key or certificate | Binding required | Binding not required |
|---|---|---|
| Proposed and established as the outermost actor's | MUST bind the token to it | MUST bind the token to it |
| Proposed but not established | MUST reject the request with `invalid_request` | Unbound output (below) |
| None proposed | Missing required proof ([Proof Failures](#proof-errors)) | Unbound output (below) |
{: #output-binding-rules title="Binding by Proposed Key"}

The first row applies even where the grant or proof specification would permit a bearer access token, as {{Section 5 of RFC9449}} does.  Where the table gives an unbound output, the AS MAY issue a bearer access token.  When the table gives an unbound output and `token_type` is `N_A` ({{Section 2.2.1 of RFC8693}}), the AS MUST reject the request with `invalid_request` unless the output's specification explicitly permits an unbound output, as ID-JAG does when neither DPoP nor mTLS binding applies ([Token Contents](#common-issuance)).

## Token Contents {#common-issuance}

The AS MUST NOT substitute a different subject.  It MUST NOT translate `sub` into another namespace unless local policy establishes that both identifiers refer to the same subject.  The AS vouches for an actor that it derives from an `actor_token`; the issued token alone does not show whether the `subject_token`'s issuer endorsed that actor.

The AS MUST NOT rewrite `client_id`, `azp`, or another client identifier to represent delegation.  A JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}).

When issuing a token under this profile, an issuer MUST NOT copy an unrecognized top-level claim from an input token unless an applicable specification or local policy designates it for unchanged propagation.  The issuer's signature then attests only that an input contained the claim; a recipient that needs evidence of its origin or verification relies on the specification that defines it.  [Constructing the Issued Chain](#determine-output-chain) governs an unrecognized member of an inherited actor object.

A delegated JWT access token is a JWT access token {{RFC9068}} that carries a conforming `act` claim.  A JWT assertion grant that the AS issues MUST be a JWT authorization grant {{RFC7523}} that carries a `jti`.  For ID-JAG issuance, a valid DPoP proof requires a bound ID-JAG; the ID-JAG profile also permits certificate binding, and an unbound ID-JAG when neither DPoP nor mTLS binding applies ({{Sections 9.11.1.1 and 9.11.2.1 of ID-JAG}}).

An AS that issues a refresh token together with a token carrying `act` MUST record that chain, with any omission marking, as part of the grant.  When the accompanying delegated access token is sender-constrained, the AS MUST retain enough trusted grant state to recognize the key or certificate it established for the recorded outermost actor.

# Token Exchange {#token-exchange-processing}

When this profile applies to a Token Exchange request ([Applicability](#applicability)), the AS processes the request as [Issuing a Delegated Token](#issuance) specifies and applies any scope ceiling from [Subject Tokens](#subject-token-rules).  It MUST reject the request with `invalid_request` if its `subject_token` or `actor_token` is of a type that the AS does not support under this section or a companion profile that it implements.  For `requested_token_type`, an access token uses `urn:ietf:params:oauth:token-type:access_token`, and a JWT assertion grant uses `urn:ietf:params:oauth:token-type:jwt` unless its grant profile requires a different value, such as `urn:ietf:params:oauth:token-type:id-jag`.  Other Token Exchange requests follow {{RFC8693}} and local policy.

For a JWT access token in either input role, the AS applies {{Section 4 of RFC9068}} and checks `nbf`, when present, under {{RFC7519}}.  It replaces the RS audience check with the audience check for a `subject_token` ([JWT Access Token](#jwt-access-token-as-subject-token)) or an `actor_token` ([JWT Access Token as Actor Credential](#jwt-access-token-as-actor-token)).  The AS MUST NOT reject the token solely because `aud` omits the AS's token endpoint.  [Token Endpoint Errors](#actor-profile-error-responses) gives the error response.

[[ Note to the working group: When an AS accepts a JWT access token issued by another AS as a `subject_token` or `actor_token`, should the client use `urn:ietf:params:oauth:token-type:access_token` or `urn:ietf:params:oauth:token-type:jwt` for the corresponding type parameter?  This draft uses `access_token` in both roles.  {{Section 3 of RFC8693}} describes syntax-based identifiers for tokens issued by other parties. ]]

If a request requires DPoP proofs for two different keys, the AS MUST reject it with `invalid_request` unless a companion profile that it implements defines how to convey and validate both.

[[ Note to the working group: Do deployments use different DPoP keys for a client's refresh token and a workload's JWT assertion grant (`actor_token`) in the same exchange?  If so, should the base profile support both proofs? ]]

## Subject Tokens {#subject-token-rules}

| `subject_token` | Establishes | Continuation | Rebind | Scope ceiling |
|---|---|---|---|---|
| [JWT assertion grant](#jwt-assertion-grant-as-subject-token) | `sub`, top-level `cnf`, `act` | Allowed | Prohibited if bound; otherwise allowed | Its `scope` claim when present, otherwise the scope it would authorize if presented as the authorization grant |
| [JWT access token](#jwt-access-token-as-subject-token) | `sub`, top-level `cnf`, `act` | Allowed | Supersedes its binding | Its effective scope |
| [ID Token](#id-tokens) | `sub` only | Prohibited | Allowed; the ID Token has no binding | The subject's authority under local policy, further limited to the `actor_token`'s scope when that token carries one |
| [Refresh token](#refresh-tokens) | `sub`, recorded chain | Prohibited | Requires proof of its binding | Set by the applicable specification, if any, such as {{Section 4.3.3 of ID-JAG}} for ID-JAG issuance |
{: title="Subject Token Rules by Type"}

The AS MUST establish each item in the "Establishes" column, when present, from the validated token or, for a refresh token, from its trusted grant state.  [Presenter Transitions](#token-exchange-presenter-model) defines continuation and rebind.

These scope rules apply unless the request and its input convey authority only through another mechanism.  The issued scope MUST NOT exceed any scope ceiling that the `subject_token` sets.  The AS MUST reject the request with `invalid_scope` when:

*  no scope remains before actor-based restrictions ([Delegation Check](#delegation-check)); or
*  on a delegated exchange ([Presenter Transitions](#token-exchange-presenter-model)) whose `subject_token` sets a ceiling, the AS completes its evaluation without establishing that the ceiling covers every permission in the issued scope.

On a delegated exchange that crosses scope vocabularies, only a local policy mapping can establish that the ceiling covers every permission in the issued scope.

### JWT Assertion Grant {#jwt-assertion-grant-as-subject-token}

A JWT assertion grant uses `subject_token_type=urn:ietf:params:oauth:token-type:jwt` or a type that its grant profile defines, such as `urn:ietf:params:oauth:token-type:id-jag`.  The AS validates it as [JWT Assertion Grants](#jwt-assertion-grants) specifies, including its issuer check, with the Token Exchange error codes ([Token Endpoint Errors](#actor-profile-error-responses)).  The grant profile's rules for JWT assertion grant requests also apply, including on rebind.

For an ID-JAG, the AS applies {{Section 4.4.1 of ID-JAG}}.

### JWT Access Token {#jwt-access-token-as-subject-token}

A JWT access token uses `subject_token_type=urn:ietf:params:oauth:token-type:access_token`.  [Validating an Inbound Chain](#validate-inbound-chain) gives the issuer-trust check for any chain that the token carries.

On a rebind that supersedes the token's top-level binding without proof of possession of it ([Presenter Transitions](#token-exchange-presenter-model)), the AS MUST reject the request with `invalid_client` if client authentication is missing or fails ({{Section 5.2 of RFC6749}}).  After client authentication succeeds on such a rebind, an audience qualifies for the check below only when trusted configuration establishes that the requester is the resource server that the audience identifies or is authorized to exchange tokens from the token's issuer for that resource server.

For every JWT access token `subject_token`, the AS MUST reject the request with `invalid_request` if the token lacks `sub` or if no value of `aud` identifies an audience that local policy permits the requester to use in a `subject_token` from the token's issuer.

### ID Token {#id-tokens}

An ID Token uses `subject_token_type=urn:ietf:params:oauth:token-type:id_token`, and the AS validates it per {{OpenID.Core}}.  For audience validation, the AS treats the authenticated client as the Relying Party.  If client authentication is missing or fails, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).  After client authentication succeeds, the AS MUST reject the request with `invalid_request` if the ID Token carries `act` or if no value of its `aud` identifies the authenticated client under [Identifier Reconciliation](#identifier-reconciliation).

### Refresh Token {#refresh-tokens}

A refresh token uses `subject_token_type=urn:ietf:params:oauth:token-type:refresh_token`.  The AS MUST NOT accept a refresh token that another AS issued, or any refresh token as `actor_token`.

The AS MUST validate the refresh token and obtain its subject, authorized scope, and any chain recorded for its grant from trusted grant state, including state that it integrity-protected for itself within the token.  The recorded chain is the inbound chain, and the AS MUST carry any omission marking recorded with it into the issued token, except as [Omitting Prior Actors](#omit-prior-actors) permits.

The AS MUST reject the request with `invalid_request` unless the requester may use the refresh token under its client binding, sender constraint, rotation, and cross-client presentation policy.

## Actor Tokens {#actor-tokens}

A JWT access token uses `actor_token_type=urn:ietf:params:oauth:token-type:access_token`.  A client assertion {{RFC7523}} uses `actor_token_type=urn:ietf:params:oauth:token-type:jwt`, which a companion profile can also use for another credential.  A JWT assertion grant uses that type or one that its grant profile defines, and the AS distinguishes it from other JWTs as [Validating the Assertion](#jwt-assertion-grants-processing) specifies.  A JWT `actor_token` is a client assertion in either of these cases:

*  it is also the request's `client_assertion`, the request's `client_assertion_type` is `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, and its `sub` equals the authenticating client's `client_id`; or
*  its `iss` and `sub` both equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).

The AS MUST reject the request with `invalid_request` unless exactly one credential type that it supports applies.

For every `actor_token` type, including one that a companion profile defines, the credential MUST identify the new actor: in its top-level `sub` for a type that this document defines, or as its companion profile specifies.  The AS MUST validate any proof that the credential's type or its top-level `cnf` requires, whether or not the issued token is sender-constrained.  The AS MUST reject the request with `invalid_request` if:

*  the `actor_token` carries `act`;
*  the `subject_token` carries a chain, local policy requires the new actor to identify the same entity as the inbound outermost actor, and [Identifier Reconciliation](#identifier-reconciliation) does not establish it; or
*  the credential's issuer scopes `sub` by tenant, and no validated tenant context identifies the issuer's tenant namespace in which `sub` is unique ([Identifying the Actor](#identifying-actor)).

When several actors share one client registration, each actor SHOULD present an actor credential that names it, such as a JWT access token issued to it and bound to its key, so that each has a distinct (`act.iss`, `act.sub`).  A JWT client assertion names only the shared client.

### JWT Client Assertion {#jwt-client-assertion-as-actor-token}

A JWT client assertion makes the OAuth client itself the actor.  The AS validates it per {{RFC7523}} and MUST verify the following:

*  its `iss` is a client registered with the AS;
*  its `sub` equals that client's `client_id`;
*  it is signed with the client's private key, and the signature verifies with a public key registered for that client; and
*  local policy permits that client's assertion as an actor credential.

A client can present one client assertion as both `client_assertion` and `actor_token`.  The AS MAY then derive the actor from the client authentication it already performed.  The checks above still apply, and the AS MUST NOT reject the `actor_token` as a replay of the `client_assertion`.

If client authentication fails, including for a client assertion that is also the `actor_token`, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).  After client authentication succeeds, the AS MUST reject the request with `invalid_request` if the `actor_token` fails validation or any check above.

### JWT Access Token as Actor Credential {#jwt-access-token-as-actor-token}

For a JWT access token without `act`, the AS MUST reject the request with `invalid_request` when:

*  local policy does not trust its issuer for the actor's identity;
*  no value of its `aud` identifies an audience that the AS accepts for actor credentials; or
*  it has no top-level `cnf`, and its `sub` does not identify the authenticated client under [Identifier Reconciliation](#identifier-reconciliation).

### JWT Assertion Grant as Actor Credential {#jwt-assertion-grant-as-actor-token}

The AS validates a JWT assertion grant presented as `actor_token` as [JWT Assertion Grants](#jwt-assertion-grants) specifies, together with its grant profile's rules for validating the assertion.  The grant profile's rules for JWT assertion grant requests, such as limits on the tokens that those requests yield, apply to the exchange only where the grant profile says so.  The AS MUST reject the request with `invalid_request` when:

*  local policy does not trust its issuer for the actor's identity;
*  its `sub` does not identify the party that presents the assertion, under its grant profile or, absent a grant profile or where the profile leaves this open, under the AS's agreement with the issuer; or
*  it has no top-level `cnf`, and the AS establishes neither that its `sub` identifies the authenticated client under [Identifier Reconciliation](#identifier-reconciliation) nor, by a method that its grant profile defines, that the requester is the party that its `sub` identifies.

A client that the grant names as its redeemer is not thereby the party that `sub` identifies.  An ID-JAG's `sub` identifies the end user, and its `client_id` identifies the client that acts for that user ({{Section 3.1 of ID-JAG}}), so an ID-JAG does not identify its presenter in `sub`.  The assertion establishes only the actor's identity; it is not a delegation basis for that actor ([Delegation Check](#delegation-check)).

## Authorized Actor Claim {#may-act}

A `may_act` claim ({{Section 4.4 of RFC8693}}) in a validated `subject_token` MAY satisfy the [Delegation Check](#delegation-check) for an actor established by other means.  The AS MUST NOT copy `may_act` into any issued token.  The claim is usable only when local policy trusts the `subject_token`'s issuer to assert `may_act` for the subject and the claim's canonical identifier matches the actor under [Identifier Reconciliation](#identifier-reconciliation), using the `subject_token`'s validated tenant context, if any.

The claim's canonical identifier is (`may_act.iss`, `may_act.sub`), or (`subject_token.iss`, `may_act.sub`) when only the `subject_token` carries `iss`; without either `iss`, there is none.  If `may_act.iss` is present but not a valid StringOrURI, the AS MUST NOT use the claim and MUST NOT fall back to the `subject_token`'s `iss`.

The claim does not establish an actor, including when it names the authenticated client; [Identifying the Actor](#identifying-actor) lists the sources of a new actor.

## Presenter Transitions {#token-exchange-presenter-model}

A Token Exchange is delegated when it establishes a new actor or carries an inbound chain.  If local policy requires the client to become a new actor and no source of a new actor ([Identifying the Actor](#identifying-actor)) establishes the client as that actor, the AS MUST reject the request with `actor_unauthorized`, even when continuation would otherwise apply.

For a non-delegated exchange, the AS applies {{RFC8693}} and local policy, and MUST verify the requester's proof of possession of any top-level binding of the `subject_token`.

For a delegated exchange, the AS MUST apply exactly one of the following transitions that the `subject_token`'s type allows ([Subject Tokens](#subject-token-rules)), and MUST reject a request that meets none with `invalid_request`.  Continuation applies only when no new actor is established.

*  Bound continuation: the AS MUST verify the requester's proof of possession of the `subject_token`'s top-level binding.  A sender-constrained output keeps that binding.  The AS MAY issue an unbound token only when local policy permits removing the binding and the grant, request, and output rules permit an unbound token.
*  Bearer continuation: the `subject_token` has no top-level binding, and the authenticated requester matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation).  The output is unbound.  If binding is required, or the output's `token_type` is `N_A` and its specification does not explicitly permit an unbound output, the AS MUST reject the request with `invalid_request`.
*  Rebind: a source of a new actor ([Identifying the Actor](#identifying-actor)) establishes the new presenter.  If the `subject_token`'s type lets rebind supersede its binding, that binding needs no proof from the prior presenter; the AS still applies the type's conditions for using the `subject_token`, such as a refresh token's sender constraint.

   The AS determines the output binding under [Presenter Binding](#delegated-pop-validation), and for a sender-constrained output MUST verify the new presenter's proof under the output binding mechanism.  A DPoP proof whose key matches only the `subject_token`'s binding does not ask for binding.  A DPoP proof whose key the AS establishes as the new actor's asks for binding, even when it also proves the `subject_token`'s binding.  The AS constructs the issued chain as specified in [Constructing the Issued Chain](#determine-output-chain).

When a check on the actor, its proof, or the delegation fails, the AS MUST NOT issue a non-delegated token instead if the request does any of the following:

*  presents an `actor_token`, or another credential or parameter that a companion profile defines to establish a new actor;
*  carries an inbound chain; or
*  requires the client to become a new actor.

# JWT Assertion Grants {#jwt-assertion-grants}

A JWT assertion grant is a JWT authorization grant ({{RFC7521}}, {{RFC7523}}), such as an ID-JAG {{ID-JAG}}.  When [this profile applies](#applicability), this section covers requests that present a JWT assertion carrying `act` as the authorization grant, and Token Exchange requests that present a JWT assertion grant as `subject_token` or `actor_token`.

[Delegation in the Assertion](#grant-delegation) covers issuer trust for any delegation the grant carries.  As an [`actor_token`](#jwt-assertion-grant-as-actor-token), the grant establishes only the actor's identity.

For a delegated request, the [Delegation Check](#delegation-check) separately decides whether the outermost actor may act for the subject.

A JWT assertion grant request is an access token request that presents a JWT assertion grant in the `assertion` parameter ({{Section 2.1 of RFC7523}}), using the `jwt-bearer` grant type or, for a DPoP-bound grant, the `jwt-dpop` grant type ({{JWT-DPOP-GRANT}}).  Actor claims in client authentication assertions are outside the scope of this document.

## Validating the Assertion {#jwt-assertion-grants-processing}

The AS validates each input assertion under {{Section 3 of RFC7523}} and any applicable grant profile.  When the request establishes a new actor or carries a chain forward ([Identifying the Actor](#identifying-actor)), the `jti` claim is REQUIRED in each JWT assertion grant that the request presents, although {{RFC7523}} makes it optional.  The AS MUST distinguish a JWT assertion grant from other JWTs ({{Section 3.12 of RFC8725}}) by the grant profile's rules or, absent a grant profile, by the AS's agreement with the issuer.  An ID-JAG, for example, uses the `typ` value `oauth-id-jag+jwt`.

## Delegation in the Assertion {#grant-delegation}

When the assertion carries `act`, the AS validates the chain with the assertion as the carrier token ([Validating an Inbound Chain](#validate-inbound-chain)).  For such an assertion, the AS MUST reject the request with `invalid_grant` unless local policy trusts the assertion's `iss` to assert this delegation, from `sub` to the outermost actor, under the AS's trust agreement with that issuer.

The [Delegation Check](#delegation-check) separately decides whether the AS itself permits the outermost actor to act for the subject; its denial uses `actor_unauthorized`, except that when the client presents an ID-JAG as the authorization grant, an end-user or client denial keeps `access_denied` ([Input Validation and Grant-Specific Errors](#input-validation-errors)).

In a JWT assertion grant request, the AS carries the assertion's chain forward ([Identifying the Actor](#identifying-actor)).  If the assertion carries no top-level `cnf`, the AS MUST reject that request as an input-validation failure unless one of the following holds:

*  the authenticated client matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation); or
*  the assertion names that client as an authorized redeemer under its grant profile, as an ID-JAG's `client_id` claim does ({{Section 4.4.1 of ID-JAG}}).

The grant profile's client-binding rules also apply.  Naming a client as a redeemer authorizes it to redeem the grant, not to act as the grant's actor or to continue as the actor in Token Exchange.

An assertion is self-issued when trusted issuer and namespace information establishes that its `iss` identifies the same entity as its outermost (`act.iss`, `act.sub`); `iss` equal to `act.iss`, or string equality of `iss` and `act.sub`, is not enough.  The AS MUST reject a self-issued assertion with `invalid_grant` unless both of the following hold:

*  a specification that the AS implements expressly enables self-issued grants, and the assertion falls within the trust boundaries that the specification defines; and
*  an independent delegation basis other than the assertion establishes that the outermost actor may act for `sub`.

An AS that does not accept assertions with prior actors MUST reject one with `invalid_grant` when its actor object contains a nested `act` or when an omission marking that the AS recognizes shows that prior actors were omitted.

## Binding {#grant-binding}

When an assertion carries a top-level `cnf`, the AS MUST verify the request's proof of possession against that `cnf` as the issuer set it, using a confirmation method that it identifies and that applies to the grant type in use.  The AS MUST NOT substitute a locally registered key or certificate for that `cnf`.  If no such method applies, the AS MUST reject the assertion as an input-validation failure.  [Proof Failures](#proof-errors) gives the error for a missing or mismatched proof.

In a `jwt-dpop` grant request, a DPoP proof that the AS validates against the assertion's `cnf.jkt` also asks for an access token bound to that key ([Presenter Binding](#delegated-pop-validation)).

When a JWT assertion grant request asks for binding as described in [Presenter Binding](#delegated-pop-validation) and the assertion has no top-level `cnf`, binding is required.  The AS then rejects the request with `invalid_request` unless it has independent evidence that the proposed key is the actor's.

## Replay {#grant-replay}

A delegated use of an assertion is a request that obtains a delegated token for it, whether the request presents it as the authorization grant, as a `subject_token`, or as an `actor_token`.  In a non-delegated Token Exchange ([Presenter Transitions](#token-exchange-presenter-model)), the grant profile and local policy govern reuse of the assertion.

An assertion is single-use if either of the following holds:

*  the AS does not validate the request's proof against the assertion's top-level `cnf` (a proof used only for client authentication or to bind the issued token does not count); or
*  it is self-issued, and the specification that enables it does not expressly permit repeated redemption.

This holds even for an ID-JAG that {{Section 4.4.4 of ID-JAG}} would let a client re-submit.  While a single-use assertion remains acceptable, including any allowed clock skew, the AS MUST reject with `invalid_grant` a request that would be a further delegated use of its (`iss`, `jti`) pair.  When the grant profile scopes `jti` to a validated issuer registration, that registration and the `jti` identify the assertion in place of the (`iss`, `jti`) pair.  Any stricter single-use rule in the grant profile also applies; a validated proof of possession does not by itself permit repeated redemption.

# Authorization Code and Refresh Token Grants {#delegated-token-issuance}

## Authorization Code Grant {#authorization-code-grant}

When an independent delegation basis ([Delegation Check](#delegation-check)) establishes that the OAuth client acts as a distinct actor for the resource owner, the issued token carries `act` ([Issuing a Delegated Token](#issuance)), regardless of the requested scope.  That client is the actor, and [Identifying the Actor](#identifying-actor) gives its pair.

A DPoP proof at code redemption asks for a DPoP-bound access token, including when it also proves the code's binding ({{Section 10 of RFC9449}}).  A proof first presented at redemption, even with PKCE, does not by itself establish that its key is the actor's ([Presenter Binding](#delegated-pop-validation)).

## Refresh Token Grant {#refresh-token-grant}

On the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the recorded chain and omission marking into the refreshed token unchanged, or reject the request.  It MUST NOT omit actors.  Expiry of a token that carried the chain does not affect the request.  The check that a carried outermost actor does not identify the issued token's subject ([Constructing the Issued Chain](#determine-output-chain)) still applies, as does the [Delegation Check](#delegation-check), with the [refresh denial](#refresh-denials) codes.

On this grant, a DPoP proof asks for a DPoP-bound access token ({{Section 5 of RFC9449}}), including a proof that also proves the refresh token's binding.  The requirement to establish the actor's key ([Presenter Binding](#delegated-pop-validation)) concerns the delegated token's `cnf`, not a refresh token's binding to the client that holds it.

[Validating an Inbound Chain](#validate-inbound-chain) specifies the issuer-trust and visible-depth rechecks of the recorded chain.  [Token Contents](#common-issuance) specifies what the AS records with the grant, and [Token Endpoint Errors by Operation](#iv-errors) gives the errors for an unusable refresh token.

# Resource Server Processing {#resource-server-processing}

## Validating a Delegated Request {#validating-delegated-requests}

The RS uses the following procedure for a JWT access token or an active [introspection response](#token-introspection).  It evaluates the request as delegated when `act` is present or the operation requires delegated access.  For introspection, the presence of `chain_complete` or trusted token-specific information that the token was issued as delegated also triggers this procedure.  Otherwise, the RS can serve the request as non-delegated, even at a resource whose `actor_profiles_required` lists a profile.

When evaluating a delegated request, the RS MUST perform these checks:

1.  Obtain validated claims by one of the following methods:

    *  local JWT validation of the token under {{Section 4 of RFC9068}}, and of `nbf`, when present, under {{RFC7519}}; or
    *  token introspection, using the active response from the trusted introspection endpoint for this RS's query ({{Sections 2.2 and 4 of RFC7662}}) in place of local JWT validation.

    With either method, verify the token's sender constraint when present.  Validate `cnf.jkt` under {{Section 7 of RFC9449}} and `cnf.x5t#S256` under {{Section 3 of RFC8705}}.  Verify issuer trust for the claims, including the outermost (`act.iss`, `act.sub`) pair when both members are valid StringOrURI values.
2.  Reject a token without `act` or with more visible hops than the RS's depth limit, and apply any complete-chain requirement of [Delegation Chains](#delegation-chains) that the RS's policy sets.  Where conformance is required ([Applicability](#applicability)), apply [Actor Object](#actor-object-structure) to every visible actor object; otherwise, local rules govern a nonconforming `act`, and the RS infers no semantics for absent claims.
3.  Reject the token if an outermost actor with the (`act.iss`, `act.sub`) pair from step 1 identifies the subject ([Actor Identity](#profile-invariants)).
4.  For an outermost actor with that pair, establish both that the subject has authority for the operation and that the current actor may exercise it for this subject.  The RS can base the actor check on a delegation authorizing that actor for that subject, or on the token's `scope` when it trusts the issuer to grant that scope for the subject and actor together.  When local policy expects `client_id` or `azp` to identify the actor, the actor check includes [Identifier Reconciliation](#identifier-reconciliation).

A DPoP proof alone does not establish a sender constraint for a token without a top-level `cnf`.  When the request uses the DPoP authentication scheme, the RS applies {{Section 7.1 of RFC9449}}.  A token whose `cnf` carries only confirmation methods that the RS does not support fails validation.

The RS responds to a failed check as follows:

*  For a token that fails step 1, 2, or 3, the RS MUST reject it with HTTP 401 and `invalid_token` ({{Section 3.1 of RFC6750}}), except that a DPoP proof failure follows {{Section 7 of RFC9449}}.
*  If the token lacks a required scope or the subject lacks authority for the operation, the RS rejects the request as it would a non-delegated request.
*  If the token meets the operation's scope requirements, if any, and the subject has the operation's authority, a step 4 actor check that concludes without establishing that the actor may exercise that authority is an actor denial.  For an actor denial, the RS MUST respond with HTTP 403 and `actor_unauthorized` in the `error` attribute of the `WWW-Authenticate` challenge for the request's authentication scheme ({{Section 3 of RFC6750}} for Bearer, {{Section 7.1 of RFC9449}} for DPoP).  When local policy requires concealing which authorization check failed, the RS MUST instead respond to an actor denial as it does when the subject lacks authority for the same operation, so that the status code, challenge, and body do not distinguish the two denials.
*  A temporary failure that prevents a check from reaching a decision is a server error (HTTP 5xx), so that the client can retry.

Outside its trust domain, the RS MUST NOT reveal actor-specific reasons for a rejection beyond the error code, including in `error_description`.

## Token Introspection {#token-introspection}

This section applies only to active introspection responses; {{Section 2.2 of RFC7662}} governs an inactive response.

An active introspection response for a delegated token contains:

*  `sub`: REQUIRED.  The subject.
*  `act`: REQUIRED.  The actor object, structured as in the JWT form ([Actor Object](#actor-object-structure)).
*  `scope`: REQUIRED when the token has a scope.  The token's effective scope.
*  `iss`: REQUIRED when the AS has a stable issuer identifier.
*  `cnf`: REQUIRED for a sender-constrained token, as {{Section 6.2 of RFC9449}} and {{Section 3.2 of RFC8705}} specify.
*  `chain_complete`: OPTIONAL.  Whether the returned chain is complete.

The AS MUST return the chain as issued, except that it MAY filter whole inner actor objects under local privacy policy.  Filtering preserves the outermost actor and the order and contents of retained actors apart from their nested `act`.

The AS MUST return `"chain_complete": false` for any known omission from the chain it delivers, including filtering for this response ([Delegation Chains](#delegation-chains)).  If the AS knows that the issued chain already omitted actors, it MUST also return the marking defined by the permitting profile or agreement.  The AS MAY return `"chain_complete": true` only when it has established that the issued chain was complete and the response includes every actor in it.  In every other case, the AS MUST omit the member.

The RS applies [Validating a Delegated Request](#validating-delegated-requests) to the response.  A known omission leaves the subject and current actor available for authorization, subject to the RS's chain policy.

# Token Endpoint Errors {#actor-profile-error-responses}

When this document specifies an OAuth error code for a failed check, the AS MUST return that code, as adjusted by this section for Token Exchange and for multiple failures, in an error response as specified in {{Section 5.2 of RFC6749}}.

When a temporary failure prevents a required check from completing, such as when the revocation service is unavailable, the AS returns a server error (HTTP 5xx), and the client can retry the request.

The following table gives the error for each operation and failed decision.  [Input Validation and Grant-Specific Errors](#input-validation-errors) and [Proof Failures](#proof-errors) give the grant and mechanism exceptions, and [Multiple Failures](#error-precedence) applies when several checks fail.  Resource access errors are specified in [Validating a Delegated Request](#validating-delegated-requests).

| Operation | Failed decision | Error |
|---|---|---|
| Any token request | Required client authentication is missing or fails | `invalid_client` |
| Token Exchange | Input validation fails, including an unusable subject or actor token | `invalid_request` ({{Section 2.2.2 of RFC8693}}) |
| [JWT assertion grant request](#jwt-assertion-grants) | Input validation fails | `invalid_grant` ({{Section 3.1 of RFC7523}}, {{Section 5 of JWT-DPOP-GRANT}}) |
| Authorization code | Input validation fails | `invalid_grant` for an invalid, expired, or revoked code. Otherwise `invalid_request`. |
| Refresh grant | Input validation fails | `invalid_grant` for an invalid, expired, revoked, or unusable refresh token; the [refresh denial](#refresh-denials) row for a chain-policy failure; otherwise `invalid_request` |
| Companion-defined grant | Input validation fails | The companion's error, otherwise `invalid_request` |
| Any grant except refresh | The [Delegation Check](#delegation-check) denies delegation, or a delegation requirement is unmet | `actor_unauthorized`, or `access_denied` for an end-user or client denial when the client presents an ID-JAG as the authorization grant |
| Delegated issuance, except on the refresh grant | The authority limit alone leaves none of the requested scope | `invalid_scope`, or `actor_unauthorized` if local policy bars the actor from acting for the subject at the requested resource |
| Token Exchange | A scope check of [Subject Tokens](#subject-token-rules) fails | `invalid_scope` |
| Delegated issuance | A required profile is not established ([Protected Resource Metadata](#protected-resource-metadata)) | `invalid_target` |
| Refresh grant | A [refresh denial](#refresh-denials) | `invalid_grant` if no refresh under the grant can succeed for that reason; otherwise `invalid_scope` when the requested scope causes it, or `invalid_target` ({{Section 2 of RFC8707}}) when the requested resource causes it |
| [JWT assertion grant request](#jwt-assertion-grants) using an ID-JAG | Required proof is missing for a grant carrying `cnf.jkt`, or for a grant with no `cnf` when binding is required | `invalid_grant` ({{Section 9.11.1.2.2 of ID-JAG}}, {{Sections 9.11.1.2.4 and 9.11.2.2 of ID-JAG}}) |
| DPoP proof required | Missing proof, except as in the preceding row; invalid proof; or required nonce | `invalid_dpop_proof`, or `use_dpop_nonce` with a `DPoP-Nonce` header for a required nonce ([Proof Failures](#proof-errors)) |
{: #iv-errors title="Token Endpoint Errors by Operation"}

`actor_unauthorized` is an extension error permitted by {{Section 2.2.2 of RFC8693}}.

## Refresh Grant Denials {#refresh-denials}

The refresh denial row applies on the `refresh_token` grant when the AS denies delegation, a delegation requirement is unmet, the authority limit alone leaves none of the requested scope, or the recorded chain fails a complete-chain requirement.  A refresh token is unusable when an issuer-trust or visible-depth recheck ([Validating an Inbound Chain](#validate-inbound-chain)) fails, when the AS cannot carry its recorded chain, or when the refresh denial row gives `invalid_grant`.

## Input Validation and Grant-Specific Errors {#input-validation-errors}

When a rule calls a failure an input-validation failure, the grant type determines the error ([Token Endpoint Errors by Operation](#iv-errors)).

On Token Exchange, a JWT assertion grant failure for which this document or a grant profile gives `invalid_grant` uses `invalid_request` instead.  For an ID-JAG `subject_token`, if the AS declines a requested `resource` that the ID-JAG permits, it returns `invalid_target`.  For other conditions that {{Section 4.4.3 of ID-JAG}} maps to `invalid_grant` or `access_denied`, it returns `invalid_request`.  When the client presents an ID-JAG as the authorization grant, an end-user or client denial for which that section specifies `access_denied` retains that code.

Input-validation failures include:

*  an invalid or policy-unacceptable input;
*  a missing required claim or an invalid actor object;
*  a failed identifier reconciliation that processing requires, other than the `may_act` match; and
*  an inbound chain that cannot be carried into the issued token, except a recorded chain on the `refresh_token` grant.

## Proof Failures {#proof-errors}

If a DPoP-bound JWT assertion grant is presented with the `jwt-bearer` grant type, an AS that supports `jwt-dpop` rejects the request with `invalid_grant`, whether or not the request carries a DPoP proof ({{Section 5.2 of JWT-DPOP-GRANT}}).

For a missing required DPoP proof, [Token Endpoint Errors by Operation](#iv-errors) applies on every grant type, including `jwt-dpop` ({{Section 5 of JWT-DPOP-GRANT}}).  When binding is required without a particular mechanism, and the request uses none of the mechanisms that the AS accepts, the AS uses `invalid_request`.

For any other missing required proof, and for a proof that is present but invalid, the AS uses the code that the proof's mechanism defines for that failure, such as those in {{Sections 5 and 8 of RFC9449}} for DPoP.  If the mechanism defines none, the failure is an input-validation failure.  A valid proof whose key does not match the binding that it is meant to prove is an input-validation failure.

[[ Note to the working group: Section 9.11.1.2.2 of ID-JAG and Section 5 of the JWT-DPoP grant draft require different errors for a missing proof when the client presents a DPoP-bound ID-JAG as the authorization grant.  This document follows ID-JAG until the two align. ]]

## Multiple Failures {#error-precedence}

When several checks fail, the AS can return the error for any of them, except as follows or where the applicable specifications require an order:

*  When a client assertion that is also the `actor_token` fails client authentication, the AS returns `invalid_client` ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)).
*  When a temporary failure prevents a required check from completing, the AS returns a server error ([Token Endpoint Errors](#actor-profile-error-responses)) even where another exception would apply, unless it has established that client authentication failed, in which case it returns the client-authentication error.
*  On the `refresh_token` grant, an `invalid_grant` error for the refresh token takes precedence over an error establishing the output key.

# Metadata {#metadata-and-discovery}

## Authorization Server Metadata {#authorization-server-metadata}

`actor_profiles_supported`:
: OPTIONAL.  An AS metadata ({{RFC8414}}) JSON array of the profile identifier URIs ([Protected Resource Metadata](#protected-resource-metadata)) whose profiles the AS can satisfy in the delegated tokens that it issues, under the conditions that each profile defines.  The array includes any identifier that another listed identifier satisfies, so that a client can compare it with a resource's `actor_profiles_required` without recognizing each identifier.  An omitted parameter makes no claim about support.

`authorization_grant_profiles_supported`:
: OPTIONAL.  The AS metadata ({{RFC8414}}) array that {{ID-JAG}} defines.  An AS that processes JWT assertion grants carrying `act` under this profile SHOULD include `urn:ietf:params:oauth:grant-profile:actor-profile`.  The value advertises the processing of [JWT Assertion Grants](#jwt-assertion-grants) on the paths where the AS applies this profile, not the grant types that the AS accepts.

  An AS that advertises `urn:ietf:params:oauth:grant-profile:actor-profile` MUST list in `grant_types_supported` each grant type it accepts for requests that present such assertions as the authorization grant: `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:jwt-dpop` ({{Section 5.2 of JWT-DPOP-GRANT}}), or both.

Metadata does not guarantee that a particular request, or every combination of advertised capabilities, is accepted.

## Protected Resource Metadata {#protected-resource-metadata}

`actor_profiles_required`:
: OPTIONAL.  A Protected Resource Metadata ({{RFC9728}}) JSON array of profile identifier URIs ([Extension Points](#companion-profile-extensibility)).  Delegated access to the resource requires every listed profile.  An absent parameter or an empty array makes no such claim.  An RS that expects delegated requests to carry actor information conforming to this profile SHOULD list `urn:ietf:params:oauth:actor-profile:base`, which identifies this profile.

  The array applies to the whole resource; an RS whose requirement depends on the path MAY list a profile that only some paths require.  An AS then applies every listed profile to each delegated token that it issues for the resource, whichever paths the token will be used on.  A deployment that needs different requirements for different paths can give them distinct resource identifiers ({{Section 3.1 of RFC9728}}).

When an AS knows, from configuration or this metadata, that a resource requires one or more profiles, it MUST reject with `invalid_target` ({{Section 2 of RFC8707}}) a request that would produce a delegated token for that resource unless it establishes that the token satisfies each of them.  When the applicable specifications permit the AS to issue for a subset of the requested resources, this requirement applies to each resource the issued token covers.

An AS cannot establish that a token satisfies a profile whose identifier it does not recognize, so it rejects a request that would produce a delegated token for a resource that lists one.  An opaque access token satisfies this profile when a documented introspection path, not inferred from this parameter, provides equivalent actor information ([Token Introspection](#token-introspection)).

The following is an example of Protected Resource Metadata for a resource that requires conforming actor information:

~~~json
{
  "resource": "https://api.travel-provider.example",
  "authorization_servers": ["https://as.travel-provider.example"],
  "actor_profiles_required": [
    "urn:ietf:params:oauth:actor-profile:base"
  ]
}
~~~

# Extension Points {#companion-profile-extensibility}

A companion profile MUST specify the items in every applicable row of the table below for each extension that it defines, and the following for each input type that it defines, including a `subject_token` type, an `actor_token` type, and a grant type:

*  how an issuer recognizes it unambiguously ({{Section 3.12 of RFC8725}}), including when other types share its token type URI;
*  whether a proof of its binding also asks for a bound output; and
*  its validation rules, including its issuer checks, proof requirements, and replay protection, each stated directly, by reference with any differences, or as not applicable.

The following table gives the items for each kind of extension:

| Extension | The companion profile specifies |
|---|---|
| `subject_token` type | Its row of [Subject Tokens](#subject-token-rules), including whether an allowed rebind requires proof of the input's binding or supersedes it |
| `actor_token` type | How the validated credential yields (`act.iss`, `act.sub`) |
| Grant type | Its input-validation error; whether an assertion that it uses may be redeemed more than once; and whether redemption carries the chain forward or can establish a new actor |
| Output type | That its issuers follow [Issuing a Delegated Token](#issuance); where `act` and the binding appear; how recipients identify its issuer and validate its binding; and whether an unbound output is permitted |
| Source of a new actor | The requests to which it applies; how it authenticates the actor, sets (`act.iss`, `act.sub`), and proves the new presenter |
| Actor-key method | The requests to which it applies, and how the issuer establishes the key as the actor's |
| Top-level claim | Whether an issuer carries it unchanged, recomputes it, or omits it when issuing from an input that carries it; and how recipients process a token or introspection response without it |
| Data aligned to the visible chain | The alignment, and the behavior when coverage is partial or when filtering or omission hides part of the chain |
| Profile identifier | Its URI; what a delegated token or introspection response must carry to satisfy it, including whether that includes conformance to this profile; any other identifiers that it satisfies; and the conditions under which an AS that lists it in `actor_profiles_supported` can issue tokens that satisfy it |
{: title="Requirements for Extensions"}

A JWT assertion grant can serve as an `actor_token` under [JWT Assertion Grant as Actor Credential](#jwt-assertion-grant-as-actor-token) without a companion profile when the AS can establish its presenter under the rules of that section.

A companion profile MUST preserve the meanings of `sub`, the (`act.iss`, `act.sub`) pair, the order of the nested chain, and the top-level `cnf` claim.  It MUST NOT treat `act.iss`, nested `act` objects, or `cnf` as independently trusted evidence about prior hops.

An implementation of this document alone MUST ignore claims, metadata parameters, and introspection response members that it does not recognize, unless another specification or local policy defines them.

# Security Considerations

## Forged Actor Claims {#delegation-chain-integrity}

An attacker who can inject or forge `act` claims can impersonate any actor and exercise a subject's authority.  Recipients therefore validate the token and trust its issuer before reading actor claims ([Validating an Inbound Chain](#validate-inbound-chain), [Validating a Delegated Request](#validating-delegated-requests)).  An AS that grants actors from another domain the same rights as its own, without an explicit trust decision, extends the reach of a compromised upstream issuer.  An actor that issues a JWT assertion grant naming itself as the outermost actor authenticates the grant with its signature but does not thereby establish that the subject delegated to it ([Delegation in the Assertion](#grant-delegation)).

## Confused Deputy and Authorization Bypass

An RS that evaluates only `sub` when `act` is present can let an actor exercise authority that it was never granted for that subject.  An RS that applies the actor check of [Validating a Delegated Request](#validating-delegated-requests) on some request paths but not others, including introspection-based paths, lets an attacker bypass its actor policy.  Clients can also overinterpret a profile listed in `actor_profiles_required` when the paths a deployment documents differ from those it enforces.

## Subject Namespace Translation {#subject-namespace-translation}

Trust to translate `sub` into another namespace is separate from trust to sign tokens.  A translated `sub` is authoritative only within the trust context of the issuer that translated it; equivalence to an upstream subject needs further evidence, such as a trust agreement or an identity-chaining mechanism.

## Presenter Binding Limits {#presenter-binding}

When a client that is not the actor redeems an unbound JWT assertion grant as its named redeemer ([Delegation in the Assertion](#grant-delegation)), that client holds any bearer token that it receives, even though the token names the grant's actor as presenter.

Rebind of a JWT access token needs no proof from the prior presenter, so a requester holding a leaked bound token can rebind it to an actor that the requester establishes and that is authorized for the subject.  The requester check on a JWT access token `subject_token` ([JWT Access Token](#jwt-access-token-as-subject-token)) limits this to the resource servers that the token's `aud` identifies and the clients that trusted configuration authorizes to exchange tokens for them, but does not show that the prior presenter agreed to the handoff.

On the `refresh_token` grant, a refreshed access token can be a bearer token when binding is not required and the request carries no proof of the recorded outermost actor's key ([Binding by Proposed Key](#output-binding-rules), [Refresh Token Grant](#refresh-token-grant)).

## Delegation Revocation {#delegation-revocation}

Token Exchange does not propagate revocation as a general property ({{Section 2.1 of RFC8693}}), so a token or refresh grant issued for a delegated input can still carry the delegation after it is revoked upstream.  [Delegation Check](#delegation-check) specifies when the AS refuses to rely on a revoked delegation.

# Privacy Considerations {#privacy}

A delegation chain can reveal user behavior, enterprise topology, software suppliers, and internal tool composition.  An issuer controls that disclosure through the audiences of its delegated tokens.  Issuers SHOULD include in an actor object they create only the optional information that the token's recipients need.  Inherited actor objects are carried unchanged unless omission is permitted ([Omitting Prior Actors](#omit-prior-actors)), and introspection can filter inner actors for a particular recipient ([Token Introspection](#token-introspection)).

# IANA Considerations

## OAuth URI Registration {#iana-oauth-uri}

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

## OAuth Extensions Error Registry {#iana-error-codes}

IANA is requested to register the following value in the "OAuth Extensions Error Registry" ({{Section 11.4 of RFC6749}}):

*  Error Name: `actor_unauthorized`
*  Error Usage Location: token error response, resource access error response
*  Related Protocol Extension: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Token Endpoint Errors](#actor-profile-error-responses) and [Validating a Delegated Request](#validating-delegated-requests) of this document

## OAuth Token Introspection Response Registry

IANA is requested to register the following value in the "OAuth Token Introspection Response" registry ({{Section 3.1 of RFC7662}}):

*  Name: `chain_complete`
*  Description: Boolean indicating whether the `act` chain in the introspection response is complete
*  Change Controller: IETF
*  Reference: [Token Introspection](#token-introspection) of this document

--- back

# Cross-Domain Delegation Example {#appendix-cross-domain}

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

## ID-JAG from the Enterprise AS {#example-id-jag}

The assistant presents Alice's ID Token as `subject_token`.  Its client assertion serves as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)), and its DPoP proof is for AgentJKT, the key to which the enterprise AS binds the ID-JAG:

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

As ID-JAG requires, `client_id` names the assistant's client registration at the travel provider.  `act.sub` is the `sub` of the assistant's client assertion (its `client_id` at the enterprise AS), and `act.iss` is the enterprise AS ([Identifying the Actor](#identifying-actor)).

## Access Token from the Travel Provider AS {#example-access-token}

The assistant redeems the ID-JAG with the `jwt-dpop` grant type and a DPoP proof for AgentJKT, and authenticates with its client registration at the travel provider:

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

## Access Token for the Inventory Service {#example-inventory-token}

The booking tool cannot present the access token to the inventory service, because that token is bound to AgentJKT.  It exchanges the access token at the travel provider AS, presenting its client assertion as both `client_assertion` and `actor_token`, and a DPoP proof for its own key, ToolJKT:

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

The access token's `aud` names the booking tool's API, an audience that the tool may use in a subject token ([JWT Access Token](#jwt-access-token-as-subject-token)).

The exchange is a presenter rebind ([Presenter Transitions](#token-exchange-presenter-model)).  The AS confirms that the tool may act for Alice, adds it as the outermost actor over the inbound chain, and binds the token to ToolJKT, which the tool's client authentication and DPoP proof establish as its key ([Presenter Binding](#delegated-pop-validation)).

The access token's `booking:create` scope sets the ceiling.  For the inventory service, this AS's policy maps `booking:create` to `inventory:check`, because checking inventory there is within the authority to create a booking ([Subject Tokens](#subject-token-rules)):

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

`act.sub` is the tool's `client_id`, and `act.iss` is the AS at which it is registered ([Identifying the Actor](#identifying-actor)).  The inventory service authorizes Alice and the booking tool; the assistant is prior-actor context, kept for audit ([Validating an Inbound Chain](#validate-inbound-chain)).

# Service-to-Service Delegation Example {#appendix-service-to-service}

A billing job runs as a workload, and a report worker acts for it.  Both the subject and the actor are workloads, and the resource authorizes them as a pair.

| Party | Identifier |
|-------|------------|
| Billing job (subject) | `https://workloads.example.com/billing-job` |
| Report worker (actor) | `https://workloads.example.com/report-worker` |
| AS | `https://as.example.com` |
| Reports API | `https://reports.example.com` |
{: title="Parties in the Service-to-Service Example"}

The billing job hands its access token for the Reports API to the report worker.  The worker exchanges it at the AS, presenting its client assertion as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)), and a DPoP proof for its key, WorkerJKT.  In this presenter rebind, the AS issues a token bound to WorkerJKT:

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

The Reports API validates the token and the DPoP proof for WorkerJKT.  It then makes both checks of step 4 of [Validating a Delegated Request](#validating-delegated-requests): the billing job holds `reports:generate`, and local policy lets the report worker exercise it for the billing job.  If that policy names only the billing job, a token in which the same worker acts for another job fails the actor check.  The Reports API rejects that token with `actor_unauthorized`, although the worker's own credentials are valid.

Local policy authorizes the report worker to run a long report job that can outlast the billing job's access token.  The AS therefore also returns a refresh token ({{Section 2.2.1 of RFC8693}}) and records the `act` chain for the grant ([Token Contents](#common-issuance)).  The worker is a confidential client, so the refresh token is bound to that client, not to WorkerJKT ({{Section 5 of RFC9449}}).  To refresh, the worker authenticates with a new client assertion and presents a new DPoP proof for WorkerJKT:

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

Client authentication establishes that the requester is the recorded outermost actor, and the DPoP proof shows that it holds WorkerJKT, so the AS binds the refreshed token to that key ([Binding by Proposed Key](#output-binding-rules)).  The AS carries the recorded chain into the refreshed token:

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

## Workers That Share a Client Registration {#example-shared-client}

In a variation of this flow, two report workers run under one client registration, `report-service`, and each authenticates as that client.  Each worker presents as `actor_token` a JWT access token that `https://idp.example.com` issued to it, addressed to the AS and bound to the worker's own key ([JWT Access Token as Actor Credential](#jwt-access-token-as-actor-token)), and sends a DPoP proof for that key.  The Reports API's policy lets only worker A act for the billing job:

| Issued token | Worker A | Worker B |
|---|---|---|
| `client_id` | `report-service` | `report-service` |
| `act.iss` | `https://idp.example.com` | `https://idp.example.com` |
| `act.sub` | `worker-a` | `worker-b` |
| `cnf.jkt` | WorkerAJKT | WorkerBJKT |
| Reports API | Accepts | HTTP 403, `actor_unauthorized` |
{: title="Workers Sharing a Client Registration"}

Had each worker presented the shared client's assertion as `actor_token`, both tokens would carry the same (`act.iss`, `act.sub`), and the Reports API could not tell the workers apart ([Actor Tokens](#actor-tokens)).

# Acknowledgments
{:numbered="false"}

The author thanks the OAuth Working Group for the specifications on which this profile builds.

# Document History
{:numbered="false"}

[[ To be removed from the final specification ]]

-03

* Narrowed the base to actor representation, chain propagation, presenter binding, and resource server validation, and left multi-target Token Exchange requests to the underlying specifications.
* Removed the Transaction Token and TTS rules, workload credentials, `sub_profile`, and `entity_profiles_supported`.
* Rewrote the processing as one issuance procedure for every grant, with each grant section defining only its inputs, and removed the deployment and capability-signaling guidance.
* Applied the profile only where it is required or elected, and only to inputs that have a validation profile.
* Rejected an actor that identifies the subject, and made client-based actor identifiers stable, unique across tenants, and valid as `act.sub`.
* Bound tokens only to a key established as the actor's, including on refresh from retained grant state, and required binding when it is requested and established.
* Gave each subject token type its continuation, rebind, and scope-ceiling rules.
* Removed the `may_act` path: in Token Exchange, only an `actor_token` or a companion-defined source establishes a new actor, and `may_act` can only authorize it.
* Accepted a JWT assertion grant as an `actor_token` when its `sub` identifies the party that presents it, and counted an assertion's delegated uses across input roles.
* Limited rebind of a sender-constrained JWT access token without proof of its binding to the resource servers in its `aud` and the clients authorized to exchange tokens for them.
* Limited a delegated token's authority to what the outermost actor may exercise for the subject.
* Added a redeemer check for unbound assertion grants and a proof requirement for bound ones, and separated issuer authority from local actor policy.
* Accepted self-issued assertion grants only under a specification that enables them, with an independent delegation basis.
* Limited the profile's `jti` requirement for incoming assertions and its replay restriction to delegated uses.
* Required positive evidence of chain completeness, treated a recorded refresh chain as grant state, and left total-depth enforcement and the coverage of prior-hop revocation checks to deployment or profile policy.
* Required the resource server to authorize the subject and outermost actor for delegated access, left ordinary scope and subject denials to the resource's existing rules, left the content of an inactive introspection response to {{RFC7662}}, and let it conceal an actor denial as a subject denial.
* Gave more rejections an error code, kept error precedence only where it changes the client's remedy, and specified how client-authentication failures and temporary failures affect error selection.
* Replaced the `actor_profile_required` boolean with `actor_profiles_required`, an array of required profile identifiers, replaced `actor_profile_token_exchange` with `actor_profiles_supported`, which lists the profiles an AS can satisfy, and registered `urn:ietf:params:oauth:actor-profile:base` for this profile.
* Widened the companion extension points, and allowed copying an unrecognized claim into an issued token only under a defined propagation rule.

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
