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
{: #delegation-chain-in-the-inventory-access-token title="Delegation Chain in the Inventory Access Token"}

The inventory service checks that Alice may check inventory and that the booking tool may do so for her.

{{RFC8693}} leaves open how an issuer establishes an actor from a credential, preserves that identity across token types, and binds the resulting token to the presenter.  Deployments also need a way to advertise support for those rules.

This document defines the following elements of the profile.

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

This document uses the OAuth terminology defined in {{RFC6749}} and {{RFC8693}}.  AS and RS denote authorization server and resource server.

Actor:
: A party acting for the subject.  A delegated token's top-level `act` object identifies the current actor, also called the outermost actor, and nested `act` objects identify prior actors.

Subject:
: The principal whose authorization is exercised, identified by the token's `sub` claim.

Presenter:
: The party designated to present a token: for a delegated token, the outermost actor.  A sender constraint lets a recipient verify that the presenting party holds the presenter's key; a bearer token does not identify its holder.  A Token Exchange requester can differ from the `subject_token`'s presenter.

Continuation:
: A Token Exchange that carries an inbound chain forward and establishes no new actor, so that the issued token keeps the `subject_token`'s presenter ([Presenter Transitions](#presenter-transitions)).

Rebind:
: A Token Exchange that establishes a new actor as the issued token's presenter ([Presenter Transitions](#presenter-transitions)).  The new actor can have the same (`act.iss`, `act.sub`) as the inbound outermost actor.

Delegated-Access Requirement:
: A resource policy under which a path or operation requires delegated access: the RS permits the request only when it establishes that a distinct actor is authorized to act for the subject.

Grant Profile:
: A specification that defines how a JWT assertion grant is issued and redeemed, such as ID-JAG {{ID-JAG}}.

Examples are illustrative and can omit claims, parameters, or validation steps unrelated to this profile.  This document names nested claims by dot path: `act.sub` is the `sub` member of the `act` object.

# Applicability {#applicability}

Conformance to this profile is required for a token or assertion on a path where the applicable grant profile or local policy requires it, and for a delegated token addressed to a resource that requires it ([Protected Resource Metadata](#protected-resource-metadata)).

An issuer can also elect the profile from its configuration, for example for a grant profile, an endpoint, or a resource, before it validates the request.  This profile applies to a request when conformance is required for it or the issuer elects the profile.  Otherwise, the issuer processes the request under the applicable grant and token specifications, even if an input carries `act`, with or without `iss` ({{Section 4.1 of RFC8693}}).  For a request that would produce a delegated token, an AS applies each resource's required profiles as [Protected Resource Metadata](#protected-resource-metadata) specifies, whether or not they include this profile.

This document covers the following credentials; companion profiles can add others ([Extension Points](#extension-points)).  An AS need not support every combination, and opaque access tokens as Token Exchange inputs are outside the interoperable scope of this document.

| Role | Credentials |
|------|-------------|
| Token Exchange [`subject_token`](#subject-tokens) | JWT assertion grant, JWT access token, ID Token, refresh token |
| Token Exchange [`actor_token`](#actor-tokens) | [JWT client assertion](#jwt-client-assertion), [JWT access token](#jwt-access-token-as-actor-credential) without `act`, [JWT assertion grant](#jwt-assertion-grant-as-actor-credential) without `act` |
| Issued token | JWT assertion grant, JWT access token, opaque access token with equivalent [introspection](#token-introspection) |
{: title="Credentials Covered by This Document"}

# Actor Representation {#actor-representation}

## Actor Object {#actor-object}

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

## Actor Identity {#actor-identity}

The claims of a delegated token have these roles:

| Claim | Role |
|-------|------|
| Top-level `sub` | The subject |
| Outermost (`act.iss`, `act.sub`) | The current actor's identifier |
| Inner `act` objects | Prior actors, most recent first |
| `client_id`, `azp` | The OAuth client |
| Top-level `cnf` | The current presenter's key or certificate |
{: title="Roles of Delegation Claims"}

The (`act.iss`, `act.sub`) pair is the actor's canonical identifier.  An actor identifier SHOULD remain stable across rotation of its presenter key.  Using a key thumbprint as `act.sub` changes the actor's identifier on each rotation.  Reassigning a pair to a different actor can give that actor authority under any delegation keyed to the pair.

An identifier change alone neither invalidates previously issued tokens nor transfers delegations or policy entries keyed to the old identifier.  Delegations and policy entries apply to the new identifier only when the deployment explicitly associates them with it.

An outermost actor identifies the subject in either of the following cases.

*  Its pair exactly equals the token's (`iss`, `sub`).
*  [Identifier Reconciliation](#identifier-reconciliation) establishes that the actor and the subject identify the same entity.

A token whose outermost actor identifies the subject cannot represent delegation.

A recipient MUST NOT infer delegation from `client_id`, `azp`, or other client identity alone.  When `act` is present, an implementation MUST NOT substitute `client_id`, `azp`, or another client-identity signal for it.

## Identifier Reconciliation {#identifier-reconciliation}

Using any validated tenant context, two identifiers identify the same entity in either of the following cases.

*  They are equal, and trusted context establishes that the same authority assigned both in one namespace in which they are unique.
*  Configured mapping rules establish that they identify the same entity.

String similarity and shared naming patterns satisfy neither condition.  If neither condition holds, an implementation MUST treat the identifiers as distinct and MUST reject a request or token whose processing requires them to identify the same entity.

## Delegation Chains {#delegation-chains}

Delegation chains MUST use nested `act` objects ({{Section 4.1 of RFC8693}}).  Each object is one hop, and depth is the hop count.  A token carries one linear chain; concurrent delegations use separate tokens.  In a complete chain, the innermost actor is the first actor authorized to act for the subject.  The inbound chain is an inbound token's entire `act` structure.

Visible hops are those that a recipient receives after any omission ([Omitting Prior Actors](#omitting-prior-actors)) or introspection filtering.  A known omission means that at least one prior actor is known to be absent from the delivered chain.  A party knows this when it omits or filters an actor itself, or learns of an omission from trusted information, including a recognized omission signal or `chain_complete: false`.  Only the following forms of evidence establish a chain as complete.

*  A trusted positive assertion, such as `chain_complete: true` in an introspection response ([Token Introspection](#token-introspection)) or an assertion that an applicable profile or trust agreement defines.
*  A profile or trust agreement whose guarantee covers the chain as delivered to the recipient, including any introspection filtering.

A recipient MUST NOT otherwise treat a chain as complete: an issuer that carries every actor it receives can still have received an incomplete chain, so neither a chain's shape nor the absence of an omission signal shows completeness.  A known omission takes precedence over a general guarantee of completeness.

Implementations MUST set and enforce a local maximum on visible hops (the depth limit), and can also require a complete chain.  [Validating an Inbound Chain](#validating-an-inbound-chain) says which of these policies apply to a chain that the AS recorded for a refresh token it issued.

A chain passes the depth limit if the number of visible hops does not exceed that limit, even when the chain is known to be incomplete.  A chain passes a complete-chain requirement only when it is established as complete.

An implementation MUST reject a chain that fails any of these policies that it applies.

Depth 1 is the interoperable minimum.  On a path configured to extend an inherited chain, an issuer MUST NOT reject an otherwise permitted request that extends a chain from visible depth 1 to visible depth 2 solely because of the depth limit.  On a path configured to accept nested chains, a recipient MUST NOT reject an otherwise valid chain of visible depth 2 solely because of the depth limit.

## Omitting Prior Actors {#omitting-prior-actors}

By default, an issuer that carries a chain forward or extends it includes all of it or rejects the request.  Except on the `refresh_token` grant, which never omits actors ([Refresh Token Grant](#refresh-token-grant)), an issuer MAY omit inner actor objects only when both of the following hold.

*  An applicable omission extension permits it.
*  That extension binds every party that relies on the issuer's chains, including recipients of derived tokens, to recognize the omission, and binds downstream issuers to carry its signal forward.

An extension that permits omission in an issued JWT MUST define how issuers signal the omission and how downstream issuers carry that signal forward.  A party that implements only this document cannot recognize the signal.

If the issuer knows of an omission from the inbound chain, it MUST carry the omission into the issued token under an omission extension that meets both conditions above, or reject the request.  The grant type determines the error ([Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation)).  This section's rules also apply in Token Exchange with a refresh token as `subject_token`.

An issuer that omits actors has the following obligations.

*  The issuer MUST first validate the inbound chain and construct the issued chain ([Issuing a Delegated Token](#issuing-a-delegated-token)), including the depth checks.
*  The issuer MUST omit only whole inner actor objects, keeping the rest in order and unchanged apart from their nested `act`.
*  The issuer MUST NOT omit the outermost actor object or the `act` claim.
*  The issuer MUST signal the omission in the issued token as the omission extension defines.

The omission extension also defines how recipients process a chain with a signaled omission.

# Issuing a Delegated Token {#issuing-a-delegated-token}

This section applies to every token that an AS issues under this profile.

The AS MUST perform the following steps.

1.  Validate the inputs under the applicable grant and input-type rules ([Token Exchange](#token-exchange), [JWT Assertion Grants](#jwt-assertion-grants), [Authorization Code and Refresh Token Grants](#authorization-code-and-refresh-token-grants)) and any inbound chain ([Validating an Inbound Chain](#validating-an-inbound-chain)).
2.  Determine whether the request establishes a new actor, carries a chain forward, or does neither ([Identifying the Actor](#identifying-the-actor)).
3.  Apply the [Delegation Check](#delegation-check), including its limit on the token's authority.
4.  Construct the issued `act` claim ([Constructing the Issued Chain](#constructing-the-issued-chain)).
5.  Bind the token to the outermost actor's key where binding applies ([Presenter Binding](#delegated-pop-validation)).
6.  Issue the token ([Token Contents](#token-contents)).

If the request neither establishes a new actor nor carries a chain, the AS applies the following rules.

*  If delegation is required, the AS rejects the request ([Delegation Check](#delegation-check)).
*  Otherwise, the AS applies the grant rules and this profile's rules for non-delegated requests ([Identifying the Actor](#identifying-the-actor) and, for Token Exchange, [Presenter Transitions](#presenter-transitions)).

The AS MUST validate an input before relying on its claims, and MUST complete every check before issuing a token.  When several checks fail, [Token Endpoint Errors](#token-endpoint-errors) determines which errors the AS can return.

## Validating an Inbound Chain {#validating-an-inbound-chain}

An input that carries `act` is a carrier token.  The AS MUST reject a `subject_token` or JWT assertion grant that carries `act` as an input-validation failure ([Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation)) unless the AS implements a validation profile for that input type, in this document or a companion profile.  Recognizing the input's token type URI is not enough.

Before reading any actor claim, the AS MUST validate the carrier token under the rules for its type.  It MUST then reject the input as an input-validation failure if any of the following holds.

*  A visible actor object fails the structural requirements in [Actor Object](#actor-object).
*  Local policy does not trust the carrier token's issuer to assert the outermost (`act.iss`, `act.sub`) pair.
*  The outermost actor identifies the subject ([Actor Identity](#actor-identity)).
*  The chain fails the AS's depth limit, or a complete-chain requirement that the AS applies ([Delegation Chains](#delegation-chains)).

For a chain that the AS recorded for a refresh token it issued, validating the refresh token validates the chain.  Any complete-chain requirement still applies, but the AS does not repeat the other checks above, except as local policy decides below.  Local policy decides whether the AS rechecks its trust in the issuer that asserted the recorded outermost (`act.iss`, `act.sub`) pair, and whether it rechecks the chain against its current depth limit.

A failed recheck makes the refresh token unusable ([Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation)).  A temporary failure that prevents a recheck is a server error ([Token Endpoint Errors](#token-endpoint-errors)).

Inner actor objects are prior-actor context, kept for audit and downstream use; the carrier token's signature is their only endorsement.  The AS MAY rely on the validated carrier token, and on its trust in that token's issuer, instead of validating each prior hop.  The AS MUST NOT treat prior-actor context as independently authenticated.  As {{Section 4.1 of RFC8693}} specifies, inner actor objects are informational only: no AS or RS uses them in an access-control decision, including scope determination.  Structural rules, such as the depth limit and any local limit on repeated identifiers, still apply to every actor object.

## Identifying the Actor {#identifying-the-actor}

Only the following sources establish a new actor.

*  In Token Exchange, a validated actor credential presented as `actor_token` ([Actor Tokens](#actor-tokens)).
*  On the authorization code grant, the client, when an independent delegation basis ([Delegation Check](#delegation-check)) establishes it as a distinct actor ([Authorization Code Grant](#authorization-code-grant)).
*  A source that a companion profile defines ([Extension Points](#extension-points)).

Each of the following carries the inbound chain forward and establishes no new actor.

*  Token Exchange presenter continuation ([Presenter Transitions](#presenter-transitions)).
*  A JWT assertion grant request in which the assertion carries `act` ([Delegation in the Assertion](#delegation-in-the-assertion)).
*  The `refresh_token` grant ([Refresh Token Grant](#refresh-token-grant)).
*  A grant type whose companion profile says so.

When a request neither establishes a new actor nor carries a chain, the AS MUST NOT include `act`.  The AS MUST NOT treat a request as delegated, or make the OAuth client the actor, solely because `sub` differs from `client_id` or because no actor credential is present.

The AS MUST derive the (`act.iss`, `act.sub`) of a new actor from its source according to the following rules.

*  The client, whether established by a JWT client assertion or a delegation basis: `act.sub` is its `client_id`, and `act.iss` is the registering AS's issuer identifier, unless the client-namespace rules below require a different identifier.
*  A JWT access token or a JWT assertion grant: `act.sub` is its `sub`, and `act.iss` is its `iss`.
*  A source that a companion profile defines: both values are as that profile specifies.

When an actor credential's issuer scopes `sub` by tenant, `act.sub` is the credential's `sub`.  For `act.iss`, the AS uses validated tenant context to select a stable identifier for that issuer's tenant namespace, such as a tenant-specific issuer identifier that the credential's issuer defines ([Actor Tokens](#actor-tokens)).

A pair derived from a `client_id` MUST identify one actor across all tenants the AS serves.  For each client, the AS uses a stable identifier of its client namespace as `act.iss` in every pair derived from its `client_id` in either of the following cases.

*  The AS's client identifiers are unique only within a tenant.  In this case, the namespace is that tenant's.
*  A pair using the AS's issuer identifier could equal the (`iss`, `sub`) of a different entity in a token that the AS issues.

If a request requires the client as actor and any actor credential it presents is valid ([Actor Tokens](#actor-tokens)), the AS MUST reject the request with `actor_unauthorized` in either of the following cases.

*  The AS lacks a client-namespace identifier that the rules above require.
*  The client's `client_id` is not a valid StringOrURI ({{Section 2 of RFC7519}}).

A pair derived from a client's `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).

The AS MUST reject the request as an input-validation failure if the new actor's pair equals the subject input's (`iss`, `sub`) in a namespace where that pair is unique, or if [Identifier Reconciliation](#identifier-reconciliation) otherwise establishes that the actor identifies the input's subject.

## Delegation Check {#delegation-check}

The check depends on what the request does with the actor ([Identifying the Actor](#identifying-the-actor)).

*  When the request establishes a new actor, the AS MUST confirm under local policy that the actor is authorized to act for the subject.
*  When the request carries a chain forward, the AS SHOULD evaluate the preserved relationship.

The AS MUST reject the request if local policy prohibits the relationship or a required check does not establish it.

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  A policy rule can cover a class of acting parties.  Outside Token Exchange, a client registration MAY serve as a basis only if it identifies one acting entity and the AS can derive the actor's identifier from the registration alone.  In Token Exchange, a basis authorizes an actor only after a source of a new actor has established that actor.

When the AS knows that policy requires delegation for a client and operation (a delegation requirement), it MUST enforce that requirement on every grant type the policy covers.  The AS rejects a request that fails the requirement, including an otherwise valid JWT assertion grant without `act`.

The applicable grant and input-type rules determine the authority available for the issued token.  The AS MUST limit a delegated token's authority to what the outermost actor is authorized to exercise for the subject.  A new actor or presenter key does not expand the grant's authority.

An AS with authoritative knowledge that a delegation has been revoked SHOULD refuse to issue a token that relies on it, wherever the delegation sits in the chain, including on continuation and refresh.  The AS establishes that reliance from trusted state, such as the delegation basis that it recorded for a grant, and not from nested `act` claims.

For delegation denials and scope restrictions, including on refresh, see [Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation).

## Constructing the Issued Chain {#constructing-the-issued-chain}

When the request carries an inbound chain forward, or establishes a new actor whose (`act.iss`, `act.sub`) exactly equals the inbound outermost actor's, the AS MUST issue the inbound chain as the `act` claim.  For any other new actor, including one that matches the inbound outermost actor only through a local mapping, the AS MUST add a new outermost actor object, with any inbound chain nested beneath it.

The AS MUST carry every inherited actor object and member unchanged, except as [Omitting Prior Actors](#omitting-prior-actors) permits.  A chain, object, or member is unchanged when its parsed JSON value equals the original's, including every nested actor object and extension member; member order and whitespace can differ.

When a request establishes a new actor, the AS MUST NOT issue a token whose (`iss`, `sub`) equals that actor's (`act.iss`, `act.sub`).  Unless [Identifying the Actor](#identifying-the-actor) has already rejected the request because the actor identifies the subject, the AS rejects such a request with `actor_unauthorized`.

If adding a new outermost actor would make the issued chain fail the AS's depth limit ([Delegation Chains](#delegation-chains)), the AS MUST reject the request with `invalid_request` rather than truncate the chain.

The AS MUST reject the request as an input-validation failure ([Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation)) if it cannot produce the required chain for any other reason, including when a carried outermost actor would identify the issued token's subject.  This can happen, for example, when the AS translates `sub` or issues under a different `iss`.

## Presenter Binding {#delegated-pop-validation}

In a delegated token, the top-level `cnf` claim ({{RFC7800}}) identifies the outermost actor's key or certificate.  With DPoP or mTLS, `cnf.jkt` or `cnf.x5t#S256`, respectively, MUST identify it.  A recipient MUST NOT treat a token that carries a top-level `cnf` claim as a bearer token solely because the recipient does not support the confirmation method.

A proof of possession shows that the requester holds a key, not whose key it is.  The AS MUST NOT bind a delegated token to a key or certificate that it has not established as the outermost actor's.  The proposed key is the key or certificate requested for the output.

A request asks for a sender-constrained token if any of the following holds.

*  It carries a DPoP proof ({{RFC9449}}).
*  It carries a proof under a mechanism that a deployment or companion profile defines for the output.
*  No proof selects an output binding, and the client is registered for certificate-bound access tokens ({{RFC8705}}).

A DPoP proof whose key matches only an input's binding asks for binding only where the rules for that grant or input type say so.

Binding is required when the grant type's specification, a grant profile, or local policy requires it, as when a JWT assertion grant request asks for binding and the assertion has no top-level `cnf` ([Assertion Binding](#assertion-binding)).  A binding on an input, such as a DPoP-bound refresh token, does not by itself require output binding ({{Section 5 of RFC9449}}).  Registration for certificate-bound access tokens ({{Section 3.4 of RFC8705}}) or with `dpop_bound_access_tokens` ({{Section 5.2 of RFC9449}}) does not by itself require output binding.  With `dpop_bound_access_tokens` set to `true`, the token request still requires a DPoP header.

The AS establishes a key or certificate as the outermost actor's only if one of the following holds.

*  A validated input or grant already binds the key or certificate to that actor.  This includes a refresh token bound to a key or certificate that the AS established as that actor's when it issued the refresh token.
*  The key or certificate is a confirmation key or certificate in the actor's validated credential.
*  The AS authenticates a client that is that actor under [Identifier Reconciliation](#identifier-reconciliation), and the client proves possession of the key or certificate in the same request.
*  On the authorization code grant, trusted authorization state identifies the client as the actor.  The code is also bound to the client's key through `dpop_jkt` or a DPoP proof on a pushed authorization request ({{Sections 10 and 10.1 of RFC9449}}), and the redemption request includes proof of possession of that key.
*  On the `refresh_token` grant, trusted grant state identifies the key or certificate as the one the AS established for the recorded outermost actor ([Token Contents](#token-contents)).  The refresh request also includes fresh proof of possession of that key or certificate.
*  The AS uses a method that a companion profile defines.

Except on Token Exchange continuation, which follows [Presenter Transitions](#presenter-transitions), the AS applies the following table after validating any required proof.

| Proposed key or certificate | Binding required | Binding not required |
|---|---|---|
| Proposed and established as the outermost actor's | MUST bind the token to it | MUST bind the token to it |
| Proposed but not established | MUST reject the request with `invalid_request` | Unbound output (below) |
| None proposed | Missing required proof ([proof errors](#proof-errors)) | Unbound output (below) |
{: #binding-by-proposed-key title="Binding by Proposed Key"}

The first row applies even where the grant or proof specification would permit a bearer access token, as {{Section 5 of RFC9449}} does.

Where the table gives an unbound output, the AS MAY issue a bearer access token.  For unbound output with `token_type` set to `N_A` ({{Section 2.2.1 of RFC8693}}), the AS MUST reject the request with `invalid_request` unless the output's specification explicitly permits an unbound output, as ID-JAG does when neither DPoP nor mTLS binding applies ([Token Contents](#token-contents)).

## Token Contents {#token-contents}

The AS MUST NOT substitute a different subject.  It MUST NOT translate `sub` into another namespace unless local policy establishes that both identifiers refer to the same subject.  The AS vouches for an actor that it derives from an `actor_token`; the issued token alone does not show whether the `subject_token`'s issuer endorsed that actor.

The AS MUST NOT rewrite `client_id`, `azp`, or another client identifier to represent delegation.  A JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}).

When issuing a token under this profile, an issuer MUST NOT copy an unrecognized top-level claim from an input token unless an applicable specification or local policy designates it for unchanged propagation.  The issuer's signature then attests only that an input contained the claim; a recipient that needs evidence of its origin or verification relies on the specification that defines it.  [Constructing the Issued Chain](#constructing-the-issued-chain) governs an unrecognized member of an inherited actor object.

A delegated JWT access token is a JWT access token {{RFC9068}} that carries a conforming `act` claim.  A JWT assertion grant that the AS issues MUST be a JWT authorization grant {{RFC7523}} that carries a `jti`.  For ID-JAG issuance, a valid DPoP proof requires a bound ID-JAG; the ID-JAG profile also permits certificate binding, and an unbound ID-JAG when neither DPoP nor mTLS binding applies ({{Sections 9.11.1.1 and 9.11.2.1 of ID-JAG}}).

An AS that issues a refresh token together with a token carrying `act` MUST record that chain and any known omission as part of the grant, including any omission signal needed on refresh.  When the accompanying delegated access token is sender-constrained, the AS MUST retain enough trusted grant state to recognize the key or certificate it established for the recorded outermost actor.

# Token Exchange {#token-exchange}

When this profile applies to a Token Exchange request ([Applicability](#applicability)), the AS processes the request as [Issuing a Delegated Token](#issuing-a-delegated-token) specifies and applies any scope ceiling from [Subject Tokens](#subject-tokens).  It MUST reject the request with `invalid_request` if its `subject_token` or `actor_token` is of a type that the AS does not support under this section or a companion profile that it implements.  For `requested_token_type`, an access token uses `urn:ietf:params:oauth:token-type:access_token`, and a JWT assertion grant uses `urn:ietf:params:oauth:token-type:jwt` unless its grant profile requires a different value, such as `urn:ietf:params:oauth:token-type:id-jag`.  Token Exchange requests to which this profile does not apply follow {{RFC8693}} and local policy.

For a JWT access token in either input role, the AS applies {{Section 4 of RFC9068}} and checks `nbf`, when present, under {{RFC7519}}.  It replaces the RS audience check with the audience check for a `subject_token` ([JWT Access Token](#jwt-access-token)) or an `actor_token` ([JWT Access Token as Actor Credential](#jwt-access-token-as-actor-credential)).  The AS MUST NOT reject the token solely because `aud` omits the AS's token endpoint.  [Token Endpoint Errors](#token-endpoint-errors) gives the error response.

If a request requires DPoP proofs for two different keys, the AS MUST reject it with `invalid_request` unless a companion profile that it implements defines how to convey and validate both.

## Subject Tokens {#subject-tokens}

| `subject_token` | Establishes | Continuation | Rebind | Scope ceiling |
|---|---|---|---|---|
| [JWT assertion grant](#jwt-assertion-grant) | `sub`, top-level `cnf`, `act` | Allowed | Prohibited if bound; otherwise allowed | Its `scope` claim when present, otherwise the scope it would authorize if presented as the authorization grant |
| [JWT access token](#jwt-access-token) | `sub`, top-level `cnf`, `act` | Allowed | Allowed; supersedes its binding | The scope it grants |
| [ID Token](#id-token) | `sub` only | Prohibited | Allowed; the ID Token has no binding | The subject's authority under local policy, further limited to the `actor_token`'s scope when that token carries one |
| [Refresh token](#refresh-token) | `sub`, recorded chain | Prohibited | Allowed with proof of any applicable binding | The grant's authorized scope unless an applicable specification defines how to determine authority for the requested target, as {{Section 4.3.3 of ID-JAG}} does for ID-JAG issuance |
{: title="Subject Token Rules by Type"}

The AS MUST establish each item in the "Establishes" column, when present, from the validated token or, for a refresh token, from its trusted grant state.  [Presenter Transitions](#presenter-transitions) defines continuation and rebind.

These scope rules apply unless the request and its input convey authority only through another mechanism.  That mechanism's specification then determines the authority available, and for a delegated exchange the [Delegation Check](#delegation-check) still limits it to what the outermost actor may exercise for the subject.  The issued scope MUST NOT exceed any scope ceiling that the `subject_token` sets.  The AS MUST reject the request with `invalid_scope` in either of the following cases.

*  No scope remains before actor-based restrictions ([Delegation Check](#delegation-check)).
*  On a delegated exchange ([Presenter Transitions](#presenter-transitions)) whose `subject_token` sets a ceiling, the AS completes its evaluation without establishing that the ceiling covers every permission in the issued scope.

On a delegated exchange that crosses scope vocabularies, only a local policy mapping can establish that the ceiling covers every permission in the issued scope.

### JWT Assertion Grant {#jwt-assertion-grant}

A JWT assertion grant uses `subject_token_type=urn:ietf:params:oauth:token-type:jwt` or a type that its grant profile defines, such as `urn:ietf:params:oauth:token-type:id-jag`.  The AS validates it as [JWT Assertion Grants](#jwt-assertion-grants) specifies, including its issuer check, with the Token Exchange error codes ([Token Endpoint Errors](#token-endpoint-errors)).  The grant profile's rules for JWT assertion grant requests also apply, including on rebind.

For an ID-JAG, the AS applies {{Section 4.4.1 of ID-JAG}}.

### JWT Access Token {#jwt-access-token}

A JWT access token uses `subject_token_type=urn:ietf:params:oauth:token-type:access_token`.  [Validating an Inbound Chain](#validating-an-inbound-chain) gives the issuer-trust check for any chain that the token carries.

On a rebind that supersedes the token's top-level binding without proof of possession of it ([Presenter Transitions](#presenter-transitions)), the AS MUST reject the request with `invalid_client` if client authentication is missing or fails ({{Section 5.2 of RFC6749}}).  After client authentication succeeds on such a rebind, an audience qualifies for the check below only when trusted configuration establishes that the requester is the resource server that the audience identifies or is authorized to exchange tokens from the token's issuer for that resource server.

For every JWT access token `subject_token`, the AS MUST reject the request with `invalid_request` if the token lacks `sub` or if no value of `aud` identifies an audience that local policy permits the requester to use in a `subject_token` from the token's issuer.

### ID Token {#id-token}

An ID Token uses `subject_token_type=urn:ietf:params:oauth:token-type:id_token`, and the AS validates it per {{OpenID.Core}}.  For audience validation, the AS treats the authenticated client as the Relying Party.  If client authentication is missing or fails, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).  After client authentication succeeds, the AS MUST reject the request with `invalid_request` if the ID Token carries `act` or if no value of its `aud` identifies the authenticated client under [Identifier Reconciliation](#identifier-reconciliation).

### Refresh Token {#refresh-token}

A refresh token uses `subject_token_type=urn:ietf:params:oauth:token-type:refresh_token`.  The AS MUST NOT accept a refresh token that another AS issued, or any refresh token as `actor_token`.

The AS MUST validate the refresh token and obtain its subject, authorized scope, and any chain recorded for its grant from trusted grant state, including state that it integrity-protected for itself within the token.  The recorded chain is the inbound chain for [issuance](#issuing-a-delegated-token).

The AS MUST reject the request with `invalid_request` unless the AS's rules for the refresh token's client binding, sender constraint, rotation, and cross-client presentation permit the requester to use it.

## Actor Tokens {#actor-tokens}

A JWT access token uses `actor_token_type=urn:ietf:params:oauth:token-type:access_token`.  A client assertion {{RFC7523}} uses `actor_token_type=urn:ietf:params:oauth:token-type:jwt`, which a companion profile can also use for another credential.  A JWT assertion grant uses that type or one that its grant profile defines, and the AS distinguishes it from other JWTs as [Validating the Assertion](#validating-the-assertion) specifies.  A JWT `actor_token` is a client assertion in either of the following cases.

*  It is also the request's `client_assertion`, the request's `client_assertion_type` is `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, and its `sub` equals the authenticating client's `client_id`.
*  Its `iss` and `sub` both equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).

The AS MUST reject the request with `invalid_request` unless exactly one credential type that it supports applies.

For every `actor_token` type, including one that a companion profile defines, the credential MUST identify the new actor: in its top-level `sub` for a type that this document defines, or as its companion profile specifies.  The AS MUST validate any proof that the credential's type or its top-level `cnf` requires, whether or not the issued token is sender-constrained.  The AS MUST reject the request with `invalid_request` if any of the following holds.

*  The `actor_token` carries `act`.
*  The `subject_token` carries a chain, local policy requires the new actor to identify the same entity as the inbound outermost actor, and [Identifier Reconciliation](#identifier-reconciliation) does not establish that match.
*  The credential's issuer scopes `sub` by tenant, and no validated tenant context identifies the issuer's tenant namespace in which `sub` is unique ([Identifying the Actor](#identifying-the-actor)).

When several actors share one client registration, each actor SHOULD present an actor credential that names it, such as a JWT access token issued to it and bound to its key, so that each has a distinct (`act.iss`, `act.sub`).  A JWT client assertion names only the shared client.

### JWT Client Assertion {#jwt-client-assertion}

A JWT client assertion makes the OAuth client itself the actor.  The AS validates it per {{RFC7523}} and MUST verify all of the following.

*  The assertion's `iss` is a client registered with the AS.
*  The assertion's `sub` equals that client's `client_id`.
*  The assertion is signed with the client's private key, and the signature verifies with a public key registered for that client.
*  Local policy permits that client's assertion as an actor credential.

A client can present one client assertion as both `client_assertion` and `actor_token`.  The AS MAY then derive the actor from the client authentication it already performed.  The checks above still apply, and the AS MUST NOT reject the `actor_token` as a replay of the `client_assertion`.

If client authentication fails, including for a client assertion that is also the `actor_token`, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).  After client authentication succeeds, the AS MUST reject the request with `invalid_request` if the `actor_token` fails validation or any check above.

### JWT Access Token as Actor Credential {#jwt-access-token-as-actor-credential}

For a JWT access token without `act`, the AS MUST reject the request with `invalid_request` if any of the following holds.

*  Local policy does not trust the token's issuer for the actor's identity.
*  No value of the token's `aud` identifies an audience that the AS accepts for actor credentials.
*  The token has no top-level `cnf`, and its `sub` does not identify the authenticated client under [Identifier Reconciliation](#identifier-reconciliation).

### JWT Assertion Grant as Actor Credential {#jwt-assertion-grant-as-actor-credential}

The AS validates a JWT assertion grant presented as `actor_token` as [JWT Assertion Grants](#jwt-assertion-grants) specifies, together with its grant profile's rules for validating the assertion.  The grant profile's rules for JWT assertion grant requests, such as limits on the tokens that those requests yield, apply to the exchange only where the grant profile says so.  The AS MUST reject the request with `invalid_request` if any of the following holds.

*  Local policy does not trust the assertion's issuer for the actor's identity.
*  The assertion's `sub` does not identify the party that presents the assertion, under its grant profile or, where there is no grant profile or the profile leaves this open, under the AS's agreement with the issuer.
*  The assertion has no top-level `cnf`, and the AS does not establish that its `sub` identifies the requester, either as the authenticated client under [Identifier Reconciliation](#identifier-reconciliation) or by a method that its grant profile defines.

A client that the grant names as its redeemer is not thereby the party that `sub` identifies.  An ID-JAG's `sub` identifies the end user, and its `client_id` identifies the client that acts for that user ({{Section 3.1 of ID-JAG}}), so an ID-JAG does not identify its presenter in `sub`.  The assertion establishes only the actor's identity; it is not a delegation basis for that actor ([Delegation Check](#delegation-check)).

## "may_act" (Authorized Actor) Claim {#may-act-authorized-actor-claim}

A `may_act` claim ({{Section 4.4 of RFC8693}}) in a validated `subject_token` MAY satisfy the [Delegation Check](#delegation-check) for an [independently established actor](#identifying-the-actor).  This requires that local policy trust the `subject_token`'s issuer to assert `may_act` for the subject, and that the claim's canonical identifier match the actor under [Identifier Reconciliation](#identifier-reconciliation), using any validated tenant context from the `subject_token`.  Naming the authenticated client does not establish it as the actor.  The AS MUST NOT copy `may_act` into an issued token.

The canonical identifier is (`may_act.iss`, `may_act.sub`).  If `may_act.iss` is absent, the `subject_token`'s `iss` takes its place; if both are absent, there is no canonical identifier.  If `may_act.iss` is present but not a valid StringOrURI, the AS MUST NOT use the claim and MUST NOT fall back to the `subject_token`'s `iss`.

## Presenter Transitions {#presenter-transitions}

A Token Exchange is delegated when it establishes a new actor or carries an inbound chain.

The AS MUST reject the request with `actor_unauthorized` if all of the following hold, even when continuation would otherwise apply.

*  Local policy requires the client to become a new actor.
*  Any actor credential that the request presents is valid ([Actor Tokens](#actor-tokens)).
*  No source of a new actor ([Identifying the Actor](#identifying-the-actor)) establishes the client as that actor.

For a non-delegated exchange, the AS applies {{RFC8693}} and local policy, and MUST verify the requester's proof of possession of any top-level binding of the `subject_token`.

For a delegated exchange, the AS MUST apply exactly one of the following transitions that the `subject_token`'s type allows ([Subject Tokens](#subject-tokens)), and MUST reject a request that meets none with `invalid_request`.  Continuation applies only when no new actor is established.

*  Bound continuation: the `subject_token` has a top-level binding, and the AS MUST verify the requester's proof of possession of it.  A sender-constrained output keeps that binding.  The AS MAY issue an unbound token only when local policy permits removing the binding and the grant, request, and output rules permit an unbound token.
*  Bearer continuation: the `subject_token` has no top-level binding, and the authenticated requester matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation).  The output is unbound.  If binding is required, or the output's `token_type` is `N_A` and its specification does not explicitly permit an unbound output, the AS MUST reject the request with `invalid_request`.
*  Rebind: a source of a new actor ([Identifying the Actor](#identifying-the-actor)) establishes the new presenter.  If the `subject_token`'s type lets rebind supersede its binding, that binding needs no proof from the prior presenter.  On every rebind, the AS applies the type's conditions for using the `subject_token`, such as a refresh token's sender constraint.

   On rebind, the AS determines the output binding under [Presenter Binding](#delegated-pop-validation), and for a sender-constrained output MUST verify the new presenter's proof under the output binding mechanism.  A DPoP proof whose key matches only the `subject_token`'s binding does not ask for binding.  A DPoP proof whose key the AS establishes as the new actor's asks for binding, even when it also proves the `subject_token`'s binding.  The AS constructs the issued chain as specified in [Constructing the Issued Chain](#constructing-the-issued-chain).

When a check on the actor, its proof, or the delegation fails, the AS MUST NOT issue a non-delegated token instead if any of the following holds.

*  The request presents an `actor_token`, or another credential or parameter that a companion profile defines to establish a new actor.
*  The request carries an inbound chain.
*  The request requires the client to become a new actor.

# JWT Assertion Grants {#jwt-assertion-grants}

A JWT assertion grant is a JWT authorization grant ({{RFC7521}}, {{RFC7523}}), such as an ID-JAG {{ID-JAG}}.  When [this profile applies](#applicability), this section covers requests that present a JWT assertion carrying `act` as the authorization grant, and Token Exchange requests that present a JWT assertion grant as [`subject_token`](#jwt-assertion-grant) or [`actor_token`](#jwt-assertion-grant-as-actor-credential).

A JWT assertion grant request is an access token request that presents a JWT assertion grant in the `assertion` parameter ({{Section 2.1 of RFC7523}}), using the `jwt-bearer` grant type or, for a DPoP-bound grant, the `jwt-dpop` grant type ({{JWT-DPOP-GRANT}}).  Actor claims in client authentication assertions are outside this profile, except that an assertion also presented as `actor_token` remains subject to [Actor Tokens](#actor-tokens).

## Validating the Assertion {#validating-the-assertion}

The AS validates each input assertion under {{Section 3 of RFC7523}} and any applicable grant profile.  When the request establishes a new actor or carries a chain forward ([Identifying the Actor](#identifying-the-actor)), the `jti` claim is REQUIRED in each JWT assertion grant that the request presents, although {{RFC7523}} makes it optional.  The AS MUST distinguish a JWT assertion grant from other JWTs ({{Section 3.12 of RFC8725}}) by the grant profile's rules or, absent a grant profile, by the AS's agreement with the issuer.  An ID-JAG, for example, uses the `typ` value `oauth-id-jag+jwt`.

## Delegation in the Assertion {#delegation-in-the-assertion}

When the assertion carries `act`, the AS validates the chain with the assertion as the carrier token ([Validating an Inbound Chain](#validating-an-inbound-chain)).  For such an assertion, the AS MUST reject the request with `invalid_grant` unless local policy trusts the assertion's `iss` to assert this delegation, from `sub` to the outermost actor, under the AS's trust agreement with that issuer.

The [Delegation Check](#delegation-check) separately determines whether the AS permits the outermost actor to act for the subject.  For a denial, see [Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation).

In a JWT assertion grant request, the AS carries the assertion's chain forward ([Identifying the Actor](#identifying-the-actor)).  If the assertion carries no top-level `cnf`, the AS MUST reject that request as an input-validation failure unless one of the following holds.

*  The authenticated client matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation).
*  The assertion names that client as an authorized redeemer under its grant profile, as an ID-JAG's `client_id` claim does ({{Section 4.4.1 of ID-JAG}}).

The grant profile's client-binding rules also apply.  Naming a client as a redeemer authorizes it to redeem the grant, not to act as the grant's actor or to continue as the actor in Token Exchange.

The base profile excludes self-issued delegated grants.  If trusted issuer and namespace information identifies the grant issuer and its outermost actor as the same entity, the AS MUST reject the grant with `invalid_grant`.  An `iss` equal to `act.iss`, or string equality of `iss` and `act.sub`, does not by itself establish that identity.

An AS that does not accept assertions with prior actors MUST reject one with `invalid_grant` when its actor object contains a nested `act` or when an omission signal that the AS recognizes shows that prior actors were omitted.

## Assertion Binding {#assertion-binding}

When the grant profile or local policy requires a bound assertion, the AS MUST reject the assertion as an input-validation failure if its top-level `cnf` is absent or lacks the required confirmation method.

When an assertion carries a top-level `cnf`, the AS MUST verify the request's proof of possession against that `cnf` as the issuer set it, using a confirmation method identified by `cnf` that applies to the grant type in use.  The AS MUST NOT substitute a locally registered key or certificate for that `cnf`.  If no such method applies, the AS MUST reject the assertion as an input-validation failure.  The [proof-error rules](#proof-errors) give the error for a missing or mismatched proof.

In a `jwt-dpop` grant request, a DPoP proof that the AS validates against the assertion's `cnf.jkt` also asks for binding to that key ([Presenter Binding](#delegated-pop-validation)).

When a JWT assertion grant request asks for binding as described in [Presenter Binding](#delegated-pop-validation) and the assertion has no top-level `cnf`, binding is required.  The AS then rejects the request with `invalid_request` unless it establishes the proposed key as the outermost actor's.

## Assertion Replay {#assertion-replay}

A delegated use of an assertion is a request for which the AS issues a delegated token, whether the request presents the assertion as the authorization grant, as a `subject_token`, or as an `actor_token`.  In a non-delegated Token Exchange ([Presenter Transitions](#presenter-transitions)), the grant profile and local policy govern reuse of the assertion.

An assertion is single-use unless the AS validates the request's proof against the assertion's top-level `cnf`.  Proof used only for client authentication or output binding does not count.

This single-use rule holds even for an ID-JAG that {{Section 4.4.4 of ID-JAG}} would let a client re-submit.  While a single-use assertion remains acceptable, including any allowed clock skew, the AS MUST reject with `invalid_grant` a request that would be a further delegated use of its (`iss`, `jti`) pair.  When the grant profile scopes `jti` to a validated issuer registration, that registration and the `jti` identify the assertion in place of the (`iss`, `jti`) pair.  At most one of several concurrent requests obtains a delegated token for the same single-use assertion.

Any stricter single-use rule in the grant profile also applies.  A validated proof of possession does not by itself permit repeated redemption.

# Authorization Code and Refresh Token Grants {#authorization-code-and-refresh-token-grants}

## Authorization Code Grant {#authorization-code-grant}

When an independent delegation basis ([Delegation Check](#delegation-check)) establishes that the OAuth client acts as a distinct actor for the resource owner, the issued token carries `act` ([Issuing a Delegated Token](#issuing-a-delegated-token)), regardless of the requested scope.  That client is the actor, and [Identifying the Actor](#identifying-the-actor) gives its pair.

A DPoP proof at code redemption asks for a DPoP-bound access token, including when it also proves the code's binding ({{Section 10 of RFC9449}}).  A proof first presented at redemption, even with PKCE, does not by itself establish that its key is the actor's ([Presenter Binding](#delegated-pop-validation)).

## Refresh Token Grant {#refresh-token-grant}

On the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the recorded chain and any recorded omission signal into the refreshed token unchanged, or reject the request.  It MUST NOT omit actors.  Expiry of a token that carried the chain does not affect the request.  The check that a carried outermost actor does not identify the issued token's subject ([Constructing the Issued Chain](#constructing-the-issued-chain)) still applies, as does the [Delegation Check](#delegation-check), with the [refresh denial](#refresh-denials) codes.

On this grant, a DPoP proof asks for a DPoP-bound access token ({{Section 5 of RFC9449}}), including a proof that also proves the refresh token's binding.  The requirement to establish the actor's key ([Presenter Binding](#delegated-pop-validation)) concerns the delegated token's `cnf`, not a refresh token's binding to the client that holds it.

[Validating an Inbound Chain](#validating-an-inbound-chain) specifies the issuer-trust and visible-depth rechecks of the recorded chain.  [Token Contents](#token-contents) specifies what the AS records with the grant, and [Token Endpoint Errors by Operation](#token-endpoint-errors-by-operation) gives the errors for an unusable refresh token.

# Resource Server Processing {#resource-server-processing}

## Validating a Delegated Request {#validating-a-delegated-request}

The RS uses the following procedure for a JWT access token or an active [introspection response](#token-introspection).  It evaluates the request as delegated when `act` is present or the operation requires delegated access.  For introspection, the presence of `chain_complete` or trusted token-specific information that the token was issued as delegated also triggers this procedure.  Otherwise, the RS can serve the request as non-delegated, even at a resource whose `actor_profiles_required` lists a profile.

When evaluating a delegated request, the RS MUST perform the following checks.

1.  Obtain validated claims by one of the following methods.

    *  Local JWT validation of the token under {{Section 4 of RFC9068}}, and of `nbf`, when present, under {{RFC7519}}.
    *  Token introspection, using the active response from the trusted introspection endpoint for this RS's query ({{Sections 2.2 and 4 of RFC7662}}) in place of local JWT validation.

    With either method, verify the token's sender constraint when present.  Validate `cnf.jkt` under {{Section 7 of RFC9449}} and `cnf.x5t#S256` under {{Section 3 of RFC8705}}.  Verify issuer trust for the claims, including the outermost (`act.iss`, `act.sub`) pair when both members are valid StringOrURI values.
2.  Reject a token without `act` or with more visible hops than the RS's depth limit, and apply any complete-chain requirement of [Delegation Chains](#delegation-chains) that the RS's policy sets.  Where conformance is required ([Applicability](#applicability)), apply [Actor Object](#actor-object) to every visible actor object; otherwise, local rules govern a nonconforming `act`, and the RS infers no semantics for absent claims.  If the operation requires delegated access and the outermost actor lacks the pair from step 1, reject the token unless trusted local rules identify a current actor distinct from the subject.
3.  Reject the token if an outermost actor with the (`act.iss`, `act.sub`) pair from step 1 identifies the subject ([Actor Identity](#actor-identity)).
4.  If the outermost actor has that pair or the operation requires delegated access, establish both that the subject has authority for the operation and that the current actor may exercise it for this subject.  The RS can base the actor check on a delegation authorizing that actor for that subject, or on the token's `scope` when it trusts the issuer to grant that scope for the subject and actor together.  When local policy expects `client_id` or `azp` to identify the actor, the actor check includes [Identifier Reconciliation](#identifier-reconciliation).

A DPoP proof alone does not establish a sender constraint for a token without a top-level `cnf`.  When the request uses the DPoP authentication scheme, the RS applies {{Section 7.1 of RFC9449}}.  A token whose `cnf` carries only confirmation methods that the RS does not support fails validation.

An actor denial occurs when the token meets any scope requirements of the operation, the subject has authority for the operation, and the step 4 actor check concludes without establishing that the actor may exercise that authority for the subject.

The RS responds to a failed check according to the following rules.

*  For a token that fails step 1, 2, or 3, the RS MUST reject it with HTTP 401 and `invalid_token` ({{Section 3.1 of RFC6750}}), except that a DPoP proof failure follows {{Section 7 of RFC9449}}.
*  If the token lacks a required scope or the subject lacks authority for the operation, the RS rejects the request as it would a non-delegated request.
*  For an actor denial, the RS MUST respond with HTTP 403 and `actor_unauthorized` in the `error` attribute of the `WWW-Authenticate` challenge for the request's authentication scheme ({{Section 3 of RFC6750}} for Bearer, {{Section 7.1 of RFC9449}} for DPoP).

   When local policy requires concealing which authorization check failed, the RS MUST instead respond to an actor denial as it does when the subject lacks authority for the same operation, so that the status code, challenge, and body do not distinguish the two denials.
*  A temporary failure that prevents a check from reaching a decision is a server error (HTTP 5xx), so that the client can retry.

Outside its trust domain, the RS MUST NOT reveal actor-specific reasons for a rejection beyond the error code, including in `error_description`.

## Token Introspection {#token-introspection}

This section applies only to active introspection responses; {{Section 2.2 of RFC7662}} governs an inactive response.

An active introspection response for a delegated token contains the following members.

`sub`:
: REQUIRED.  The subject.

`act`:
: REQUIRED.  The actor object, structured as in the JWT form ([Actor Object](#actor-object)).

`scope`:
: REQUIRED when the token has a scope.  The scope that the token grants.

`iss`:
: REQUIRED when the AS has a stable issuer identifier.

`cnf`:
: REQUIRED for a sender-constrained token, as {{Section 6.2 of RFC9449}} and {{Section 3.2 of RFC8705}} specify.

`chain_complete`:
: OPTIONAL.  Whether the returned chain is complete.

The AS MUST return the chain as issued, except that it MAY filter whole inner actor objects under local privacy policy.  Filtering preserves the outermost actor and the order and contents of retained actors apart from their nested `act`.

The following rules govern `chain_complete` in the response.

*  If the AS knows of any omission from the chain it delivers, including filtering for this response ([Delegation Chains](#delegation-chains)), it MUST return `"chain_complete": false`.  If the AS knows that the issued chain already omitted actors, it MUST also return any signal that the omission extension defines for introspection.
*  The AS MAY return `"chain_complete": true` only when it has established that the issued chain was complete and the response includes every actor in it.
*  In all other cases, the AS MUST omit `chain_complete`.

The RS applies [Validating a Delegated Request](#validating-a-delegated-request) to the response.  A known omission leaves the subject and current actor available for authorization, subject to the RS's chain policy.

# Token Endpoint Errors {#token-endpoint-errors}

When this document specifies an OAuth error code for a failed check, the AS MUST return that code, as adjusted by this section for Token Exchange and for multiple failures, in an error response as specified in {{Section 5.2 of RFC6749}}.  The table covers the grant types profiled here.  Extensions specify their grant-specific errors.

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
| Any | Required proof missing or invalid, or nonce required | For the assertion presented as the authorization grant, apply its profile's explicit error first.  Otherwise follow the applicable grant and proof specifications ({{Sections 5 and 8 of RFC9449}} for DPoP). |
{: #token-endpoint-errors-by-operation title="Token Endpoint Errors by Operation"}

`actor_unauthorized` is an extension error permitted by {{Section 2.2.2 of RFC8693}}.

Invalid inputs, failed required identity matches (except `may_act`), and chains that cannot be carried forward are input-validation failures.  On the `refresh_token` grant, the [refresh denial rules](#refresh-denials) apply.  In Token Exchange, assertion errors of `invalid_grant` become `invalid_request`.  When an ID-JAG is the `subject_token`, the AS returns `invalid_target` if it declines a requested resource that the ID-JAG permits, and `invalid_request` for the other conditions that {{Section 4.4.3 of ID-JAG}} maps to `invalid_grant` or `access_denied`.  In JWT assertion grant requests, that section's `access_denied` stands.

On the `refresh_token` grant, the AS returns `invalid_grant` if any of the following failures means that no refresh can succeed.
{: #refresh-denials}

*  Denied delegation.
*  An unmet delegation requirement.
*  An authority limit that alone excludes all requested scope.
*  A recorded chain that fails a complete-chain requirement.

If a refresh can still succeed, the AS reports these failures as `invalid_scope` or `invalid_target` according to the requested scope or resource.  A refresh token is unusable if an issuer-trust or depth recheck fails, its recorded chain cannot be reproduced, or no refresh can succeed under these rules.

The following rules apply to proof errors.
{: #proof-errors}

*  If a DPoP-bound JWT assertion grant is presented with the `jwt-bearer` grant type, an AS that supports `jwt-dpop` rejects the request with `invalid_grant`, whether or not the request carries a DPoP proof ({{Section 5.2 of JWT-DPOP-GRANT}}).
*  In a JWT assertion grant request, a missing proof for a DPoP-bound ID-JAG gives `invalid_grant` ({{Section 9.11.1.2.2 of ID-JAG}}).
*  When {{RFC9449}} requires a nonce, the AS returns `use_dpop_nonce` with the `DPoP-Nonce` header, subject to explicit grant-profile errors.
*  Where no explicit grant-profile error applies, a missing required DPoP proof gives `invalid_dpop_proof`.
*  On the authorization code and `refresh_token` grants, a valid DPoP proof whose key does not match the key to which the authorization code or refresh token is DPoP-bound gives `invalid_dpop_proof`.  Otherwise, a valid proof for the wrong input key is an input-validation failure.
*  If binding is required without a specified mechanism and the request uses none of the mechanisms that the AS accepts for binding, the AS returns `invalid_request`.
*  Any other proof failure without a specified error is an input-validation failure.

Unless client authentication has failed, a temporary failure that prevents a decision, such as an unavailable revocation service, gives a server error (HTTP 5xx), and the client can retry the request.  Client-authentication failure takes precedence for a client assertion that is also the `actor_token`.  On the `refresh_token` grant, an unusable refresh token takes precedence over an output-binding error ([Binding by Proposed Key](#binding-by-proposed-key)).  Otherwise, the AS follows any applicable error precedence or returns any established failure.

# Metadata {#metadata}

## Authorization Server Metadata {#authorization-server-metadata}

`actor_profiles_supported`:
: OPTIONAL.  An AS metadata ({{RFC8414}}) JSON array of the profile identifier URIs ([Protected Resource Metadata](#protected-resource-metadata)) whose profiles the AS can satisfy in the delegated tokens that it issues, under the conditions that each profile defines.  The array includes any identifier that a listed profile implies, so that a client can compare it with a resource's `actor_profiles_required` without recognizing each identifier.  An omitted parameter makes no claim about support.

`authorization_grant_profiles_supported`:
: OPTIONAL.  The AS metadata ({{RFC8414}}) array that {{ID-JAG}} defines.  An AS that processes JWT assertion grants carrying `act` under this profile SHOULD include `urn:ietf:params:oauth:grant-profile:actor-profile`.  The value advertises the processing of [JWT Assertion Grants](#jwt-assertion-grants) on the paths where the AS applies this profile, not the grant types that the AS accepts.

  An AS advertising this value MUST list the grant types it accepts for JWT assertion grant requests in `grant_types_supported`.

Metadata does not guarantee that a particular request, or every combination of advertised capabilities, is accepted.

## Protected Resource Metadata {#protected-resource-metadata}

`actor_profiles_required`:
: OPTIONAL.  A Protected Resource Metadata ({{RFC9728}}) JSON array of profile identifier URIs.  Delegated access to the resource requires every listed profile.  An absent parameter or an empty array makes no such claim.  An RS that expects delegated requests to carry actor information conforming to this profile SHOULD list `urn:ietf:params:oauth:actor-profile:base`, which identifies this profile.

  The array applies to the whole resource; an RS whose requirement depends on the path MAY list a profile that only some paths require.  An AS then applies every listed profile to each delegated token that it issues for the resource, whichever paths the token will be used on.  A deployment that needs different requirements for different paths can give them distinct resource identifiers ({{Section 3.1 of RFC9728}}).

When an AS knows, from configuration or this metadata, that a resource requires one or more profiles, it MUST reject with `invalid_target` ({{Section 2 of RFC8707}}) a request that would produce a delegated token for that resource unless it establishes that the token satisfies each of them.  When the applicable specifications permit the AS to issue for a subset of the requested resources, this requirement applies to each resource the issued token covers.

An AS cannot establish that a token satisfies a profile whose identifier it does not recognize, so it rejects a request that would produce a delegated token for a resource that lists one.  An opaque access token satisfies this profile when a documented introspection path, not inferred from this parameter, provides equivalent actor information ([Token Introspection](#token-introspection)).

A profile identifier specification MUST define its URI, the token or introspection evidence that satisfies it, any implied profiles, and the conditions under which an AS can advertise support.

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

# Extension Points {#extension-points}

A companion profile or other extension MUST preserve the subject, the meaning of every (`act.iss`, `act.sub`) pair, the order of retained actors, and the association of top-level `cnf` with the presenter.  Extensions MUST NOT treat `act.iss`, nested `act` or `cnf` as independent evidence of earlier hops.

An extension that defines a source of a new actor MUST specify the requests to which it applies, how the AS authenticates the actor, derives (`act.iss`, `act.sub`), and verifies proof from the new presenter.

A credential or grant extension MUST define recognition, issuer trust, actor derivation, authority, binding, replay and propagation wherever applicable.  An extension that defines a `subject_token` type MUST also give its row of [Subject Tokens](#subject-tokens), including whether an allowed rebind requires proof of the input's binding or supersedes it.  A supported JWT assertion grant can already serve as an [actor credential](#jwt-assertion-grant-as-actor-credential).

An extension that defines an input type, such as a `subject_token` type, an `actor_token` type, or a grant type, MUST specify how an issuer recognizes it unambiguously ({{Section 3.12 of RFC8725}}), including when other types share its token type URI.  An extension that defines a bound input type MUST specify whether a proof of the input's binding also asks for a bound output.

Implementations MUST ignore unrecognized claims, metadata parameters and introspection members unless an applicable specification or policy defines them.  An extension that defines a top-level claim MUST specify whether an issuer carries it unchanged, recomputes it, or omits it when issuing from an input that carries it, and how recipients process a token or introspection response without it.  An extension that associates evidence with actors MUST specify how the evidence aligns with the visible chain, how recipients interpret partial coverage, and how omission and introspection filtering affect that alignment.

# Security Considerations

## Forged and Untrusted Actor Claims {#forged-and-untrusted-actor-claims}

An attacker who can inject or forge `act` claims can impersonate any actor and exercise a subject's authority.  Recipients therefore validate the token and trust its issuer before reading actor claims ([Validating an Inbound Chain](#validating-an-inbound-chain), [Validating a Delegated Request](#validating-a-delegated-request)).  An AS that grants actors from another domain the same rights as its own, without an explicit trust decision, extends the reach of a compromised upstream issuer.  An actor that issues a JWT assertion grant naming itself as the outermost actor authenticates the grant with its signature but does not thereby establish that the subject delegated to it ([Delegation in the Assertion](#delegation-in-the-assertion)).

## Confused Deputy and Authorization Bypass

An RS that evaluates only `sub` when `act` is present can let an actor exercise authority that it was never granted for that subject.  An RS that applies the actor check of [Validating a Delegated Request](#validating-a-delegated-request) on some request paths but not others, including introspection-based paths, lets an attacker bypass its actor policy.  Clients can also overinterpret a profile listed in `actor_profiles_required` when the paths a deployment documents differ from those it enforces.

## Subject Namespace Translation {#subject-namespace-translation}

Trust to translate `sub` into another namespace is separate from trust to sign tokens.  A translated `sub` is authoritative only within the trust context of the issuer that translated it; equivalence to an upstream subject needs further evidence, such as a trust agreement or an identity-chaining mechanism.

## Presenter Binding Limits {#presenter-binding-limits}

When a client that is not the actor redeems an unbound JWT assertion grant as its named redeemer ([Delegation in the Assertion](#delegation-in-the-assertion)), that client holds any bearer token that it receives, even though the token names the grant's actor as presenter.

Rebind of a JWT access token needs no proof from the prior presenter, so a requester holding a leaked bound token can rebind it to an actor that the requester establishes and that is authorized for the subject.  The requester check on a JWT access token `subject_token` ([JWT Access Token](#jwt-access-token)) limits this to the resource servers that the token's `aud` identifies and the clients that trusted configuration authorizes to exchange tokens for them, but does not show that the prior presenter agreed to the handoff.

On the `refresh_token` grant, a refreshed access token can be a bearer token when binding is not required and the request carries no proof of the recorded outermost actor's key ([Binding by Proposed Key](#binding-by-proposed-key), [Refresh Token Grant](#refresh-token-grant)).

A valid proof shows that the presenter can use the bound key, not that only the outermost actor can.  When several actors can use one private key, or can obtain proofs from a signer that does not restrict them to the actor that a token names, any of them holding the token can satisfy its sender constraint.  This profile does not establish exclusive use of a key.  Deployment policy determines whether to require it, for example by giving each actor its own key, as in [Workers That Share a Client Registration](#workers-that-share-a-client-registration), or by using a signer that restricts key use to the actor that the token names.

## Delegation Revocation {#delegation-revocation}

Token Exchange does not propagate revocation as a general property ({{Section 2.1 of RFC8693}}), so a token or refresh grant issued for a delegated input can still carry the delegation after it is revoked upstream.  [Delegation Check](#delegation-check) specifies when the AS refuses to rely on a revoked delegation.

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

| Issued token | Worker A | Worker B |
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
