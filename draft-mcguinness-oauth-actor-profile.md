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
  RFC7662:
  RFC8414:
  RFC9728:
  RFC8693:
  RFC9068:
  RFC8707:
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

informative:
  RFC7009:
  RFC8725:
  RFC8792:
  RFC9396:
  I-D.ietf-oauth-identity-chaining:
  OpenID.Federation:
    title: "OpenID Federation 1.0"
    author:
      org: OpenID Foundation
    date: 2024-05-01
    target: https://openid.net/specs/openid-federation-1_0.html

...

--- abstract

This document defines a common representation of delegated actors in OAuth JSON Web Token (JWT) assertion grants and JWT access tokens.  It profiles the `act` claim defined by OAuth 2.0 Token Exchange and requires issuer-scoped actor identifiers.  It specifies how an actor is established and authorized; how the delegation chain propagates through Token Exchange, JWT assertion grants, and refresh; how the actor relates to a sender-constrained presenter; and how resource servers validate delegated requests.  With these rules, issuers and resource servers in different trust domains interpret delegated actors consistently.

--- middle

# Introduction

Delegated requests can pass through several services and trust domains.  Each recipient needs to distinguish the subject whose authorization is exercised, the actor exercising it, and the OAuth client requesting the token: `sub` identifies the authorizing principal, `act.sub` the actor, and `client_id` the client registration.  This profile makes the actor explicit in the token rather than leaving it to be inferred from client registration, without redefining client identity or subject semantics.

Alice authorizes an AI travel assistant to book a trip.  The enterprise AS issues an Identity Assertion JWT Authorization Grant (ID-JAG) naming the assistant as actor.  The assistant redeems the ID-JAG at the travel provider for an access token.  The provider's booking tool exchanges that access token for an access token to its inventory service, presenting its own credential.  Each trust domain issues a new token under its own policy, and the outermost actor changes only when a new presenter is established:

| Token | Subject | Outermost actor | Prior actor | Presenter key |
|-------|---------|-----------------|-------------|---------------|
| ID Token | Alice | | | |
| ID-JAG | Alice | Assistant | | AgentJKT |
| Access token | Alice | Assistant | | AgentJKT |
| Inventory access token | Alice | Booking tool | Assistant | ToolJKT |
{: #illustrative-use-case title="Tokens in the Travel-Booking Flow"}

In the inventory access token, the booking tool is the outermost actor, and the assistant is nested beneath it as the prior actor:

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

[Cross-Domain Delegation Example](#appendix-cross-domain) gives the requests and tokens for this flow, and [Service-to-Service Delegation Example](#appendix-service-to-service) gives a shorter flow with a resource server's authorization decision and a refresh.

OAuth 2.0 Token Exchange {{RFC8693}} defines the `act` claim for the current actor and prior actors, but leaves "the specifics of representing a composite token" to implementations ({{Section 1.1 of RFC8693}}).  It notes that the `iss` and `sub` claims together "might be necessary" to identify an actor ({{Section 4.1 of RFC8693}}), but it does not require an identifier context.  Its delegation example derives the `act` claim from the subject of the `actor_token` ({{RFC8693, Appendix A.2.5}}), but it does not specify actor validation and derivation rules for each token type, how `act` propagates across JWT assertion grants and JWT access tokens, or how the actor relates to a sender-constrained presenter.  Without a common profile, deployments face four interoperability gaps:

*  **No issuer-scoped actor identity.** Without an identifier context for `act.sub`, a recipient cannot tell which namespace an actor identifier belongs to.
*  **Inconsistent actor representation across token types.** Actor context has no representation that survives transformation between JWT assertion grants and JWT access tokens, or that ties the outermost actor to the sender-constrained presenter's key.
*  **Implicit delegation via client identity.** A client registration alone might not identify the actor, particularly when one registration serves several agents or workloads, when requests pass through intermediaries, or when tokens cross trust domains.
*  **No discovery for actor-profile support.** Neither AS metadata {{RFC8414}} nor Protected Resource Metadata {{RFC9728}} defines parameters for advertising actor-profile support.

This document profiles `act` to close those gaps.  It defines:

*  Issuer-scoped actor identifiers.
*  Rules for validating, extending, and preserving actor information when tokens are exchanged or reissued.
*  Presenter continuation and rebind rules for sender-constrained tokens, including upgrades from bearer tokens.
*  Resource server authorization of the subject and the outermost actor, identified by (`act.iss`, `act.sub`), and metadata for advertising profile support.
*  Extension points for companion profiles that provide additional delegation evidence.

This profile applies to human, service, workload, and AI agent delegation.  The requirements of the underlying specifications, including {{RFC8693}}, {{RFC9068}}, and {{RFC9449}}, continue to apply unless this document states otherwise.

## Relationship to Related Work

*  **OAuth Token Exchange ({{RFC8693}})** defines the `act` claim and exchange mechanism profiled here.
*  **Identity Chaining ({{I-D.ietf-oauth-identity-chaining}})** propagates subject identity across domains and can be combined with this profile's actor representation.
*  **Identity Assertion JWT Authorization Grant (ID-JAG, {{I-D.ietf-oauth-identity-assertion-authz-grant}})** defines how JWT authorization grants are issued and consumed.  It permits `actor_token` inputs but leaves their processing, and whether the issued grant carries the `act` claim, to future profiles or extensions.  This document is one such profile.

# Conventions and Definitions {#conventions}

{::boilerplate bcp14-tagged}

This document uses the OAuth terminology defined in {{RFC6749}} and {{RFC8693}}.  AS and RS denote authorization server and resource server, respectively.

This document uses the following terms:

Actor:
: A party that acts for the subject.  A delegated token identifies the current actor in its top-level `act` object and any prior actors in the `act` objects nested within it.  The current actor makes the request and is called the outermost actor.

Subject:
: The principal whose authorization is exercised, identified by the token's `sub` claim.

Presenter:
: The party that a token identifies as its current holder: for a delegated token, the outermost actor.  The party requesting a Token Exchange can differ from the presenter of its `subject_token`.

Delegated-Access Requirement:
: A resource policy that permits a request on a particular path or for a particular operation only when the RS establishes that a distinct actor is authorized to act for the subject.

Grant Profile:
: A specification that defines how a JWT assertion grant is issued and redeemed, such as ID-JAG {{I-D.ietf-oauth-identity-assertion-authz-grant}}.

Omission Marking:
: An indication that an issuer omitted inner actor objects ([Omitting Prior Actors](#omit-prior-actors)).  The profile or trust agreement that permits the omission defines the indication.

Examples are illustrative and can omit claims, parameters, or validation steps unrelated to this profile.  This document names nested claims by dot path: `act.sub` is the `sub` member of the `act` object, and `act.act.sub` is the `sub` member of the `act` object nested within it.

# Applicability {#applicability}

An implementation that uses this profile to represent an actor distinct from the subject MUST apply the applicable requirements of this document.

Profile conformance is required for a token or assertion in either of these cases:

*  on a path that the applicable grant profile or local policy designates as requiring it; or
*  for a delegated token for a resource that requires it, as the resource's `actor_profile_required` metadata or configuration indicates ([Protected Resource Metadata](#protected-resource-metadata)).

For an opaque access token, a documented introspection path that provides equivalent actor information meets that requirement ([Token Introspection](#token-introspection)).  Advertising support for this profile in AS metadata does not by itself require conformance.

An issuer can also elect to issue a conforming token.  It makes that election from its configuration, for example for a grant profile, an endpoint, or a resource, before it validates the request.  The shape of an inbound `act` claim, which can also carry `iss` under {{Section 4.1 of RFC8693}}, does not make that election.

In this document, this profile applies to a request when conformance is required for it or the issuer elects it.  When conformance is neither required nor elected, the issuer processes the request under the applicable grant and token specifications, even if an input carries `act`.

This document covers the following credentials.  Companion profiles can add others ([Extension Points](#companion-profile-extensibility)).

| Role | Credentials |
|------|-------------|
| Token Exchange `subject_token` | JWT assertion grant, JWT access token, ID Token, refresh token |
| Token Exchange `actor_token` | JWT client assertion, JWT access token without `act` |
| Issued token | JWT assertion grant, JWT access token |
{: title="Credentials Covered by This Document"}

An AS need not support every combination of input and issued token.  Opaque access tokens as Token Exchange inputs are outside the interoperable scope of this document.

# Actor Representation {#actor-profile}

## Actor Object {#actor-object-structure}

A conforming actor object is the JSON object value of an `act` claim with the following members:

~~~
act-object = {
  "sub"   : StringOrURI,      ; REQUIRED
  "iss"   : StringOrURI,      ; REQUIRED
  ? "act" : act-object,       ; OPTIONAL
  * StringOrURI => any        ; extension members
}
~~~

`sub`:
: REQUIRED.  The actor's identifier ({{Section 4.1 of RFC8693}}).

`iss`:
: REQUIRED.  The issuer or namespace in which `act.sub` was assigned or asserted.  `act.iss` MUST identify that context for every identifier scheme.  Implementations MUST NOT interpret `act.iss` as the issuer of the current token or credential, or as a record of which hop added the actor; these can coincide, but their roles differ.

`act`:
: OPTIONAL.  The actor object of the next prior actor.  An actor object conforms to this profile only when every actor object nested within it also conforms.

Issuers and recipients MUST ignore unrecognized members of an actor object unless another specification or local policy defines them.  Extension members identify or describe the actor ({{Section 4.1 of RFC8693}}), and their names follow the claim-name rules of {{Section 4 of RFC7519}}.  A recipient whose policy depends on an extension member, such as an actor classification, MUST NOT treat that member's absence, or a value that it does not recognize, as satisfying the policy.

An actor object without `iss` conforms to {{RFC8693}} but not to this profile.  Implementations MUST NOT infer semantics for its absent claims.  A recipient MUST reject a token or assertion that carries one when conformance is required for it ([Applicability](#applicability)) or when the recipient is an issuer that has elected to issue a conforming token.  Otherwise, an AS:

*  MAY process the object under local rules;
*  MUST NOT carry the object into a conforming token, including by adding `iss`; and
*  MUST reject, as an input-validation failure, a request that requires a conforming token.

## Actor Identity {#profile-invariants}

The claims of a delegated token have these roles:

| Claim | Role |
|-------|------|
| Top-level `sub` | The subject, whose authorization is exercised |
| Outermost (`act.iss`, `act.sub`) | The current actor's identifier |
| Inner `act` objects | Prior actors, most recent first |
| `client_id`, `azp` | The OAuth client |
| Top-level `cnf` | The current presenter's key or certificate |
{: title="Roles of Delegation Claims"}

The (`act.iss`, `act.sub`) pair is the actor's canonical identifier.  An actor identifier SHOULD remain stable across rotation of its presenter key.

An outermost actor identifies the subject in either of these cases:

*  its pair equals the token's (`iss`, `sub`) in a namespace in which that pair is unique; or
*  [Identifier Reconciliation](#identifier-reconciliation), using any validated tenant context, establishes that the actor and the subject identify the same entity.

A token whose outermost actor identifies the subject does not represent delegation; [Validating an Inbound Chain](#validate-inbound-chain), [Constructing the Issued Chain](#determine-output-chain), and [Validating a Delegated Request](#validating-delegated-requests) reject it.

A recipient MUST NOT infer delegation from `client_id`, `azp`, or other client identity alone.  When `act` is present, an implementation MUST NOT substitute `client_id`, `azp`, or another client-identity signal for it.

## Identifier Reconciliation {#identifier-reconciliation}

Two identifiers identify the same entity in either of these cases:

*  they are equal, and trusted context establishes that the same authority assigned both in one namespace in which they are unique; or
*  configured mapping rules establish that they identify the same entity.

String similarity and shared naming patterns satisfy neither condition.  If neither condition establishes that the identifiers identify the same entity, an implementation MUST treat them as distinct.  It MUST then reject a request or token whose processing requires them to identify the same entity.

## Delegation Chains {#delegation-chains}

Delegation chains MUST use nested `act` objects ({{Section 4.1 of RFC8693}}).  Each `act` object is a hop, and the number of hops is the chain's depth.  A token carries one linear chain; concurrent delegations use separate tokens.  In a complete chain, the innermost object identifies the first actor that the subject authorized.  The inbound chain is the entire `act` structure that an inbound token carries.

A hop is visible to a recipient when it appears in the chain as received, after any omission ([Omitting Prior Actors](#omit-prior-actors)) or filtering by an introspection server.  Implementations MUST set and enforce a local maximum on the number of visible hops (the depth limit), and recipients MUST reject an inbound token over that maximum as invalid.  For a chain that an AS recorded for a refresh token it issued, local policy determines whether the AS rechecks its current depth limit ([Refresh Token Grant](#refresh-token-grant)).

Depth 1 is the interoperable minimum.  On a path configured to extend an inherited chain, an issuer MUST NOT reject an otherwise permitted extension from visible depth 1 to visible depth 2 solely because of the depth limit.  On a path configured to accept nested chains, a recipient MUST NOT reject an otherwise valid chain of visible depth 2 solely because of the depth limit.  Cross-domain multi-hop implementations SHOULD support depth 4 or greater; local policy can still deny a particular delegation.

An implementation that also limits total depth MUST reject a chain unless it establishes one of the following:

*  the chain is complete and within its limit; or
*  from trusted evidence, the total depth, including every hidden actor, is within its limit.

Neither a chain's shape nor the absence of an omission marking shows that the chain is complete: an issuer that carries every actor it receives can still have received an incomplete chain.  A recognized omission marking or a `chain_complete` value of `false` establishes that the chain as delivered is incomplete.  Otherwise, a recipient MUST NOT treat the chain as complete unless it establishes completeness from one of these:

*  a trusted positive assertion, such as `chain_complete: true` in an introspection response ([Token Introspection](#token-introspection)) or an assertion that an applicable profile or trust agreement defines; or
*  such a profile or agreement whose guarantee covers the chain as delivered to that recipient, including any introspection filtering.

A recipient whose policy requires a complete chain MUST reject a chain unless it establishes completeness as described above.

## Omitting Prior Actors {#omit-prior-actors}

By default, an issuer that carries a chain forward or extends it includes all of it or rejects the request.  Except on the `refresh_token` grant, which never omits actors ([Refresh Token Grant](#refresh-token-grant)), an issuer MAY omit inner actor objects only when both of the following hold:

*  a profile or trust agreement permits it; and
*  that profile or agreement binds every party that relies on the issuer's chains, including recipients of derived tokens, to recognize the omission and carry its marking forward.

A party that implements only this document cannot recognize the marking.

An issuer that omits actors:

*  MUST first validate the inbound chain and construct the issued chain ([Issuing a Delegated Token](#issuance)), including the depth checks;
*  MUST omit only whole inner actor objects, keeping the rest in order and unchanged apart from their nested `act`;
*  MUST NOT omit the outermost actor object or the `act` claim; and
*  MUST mark the omission in the issued token as the permitting profile or trust agreement defines.

That profile or agreement also defines how introspection responses report the omission and how recipients process an incomplete chain.  An issuer that carries forward, extends, or refreshes a chain that it knows to be incomplete MUST reject the request unless omission is permitted.  Token Exchange with a refresh token as `subject_token` follows this section like any other Token Exchange.

[[ Open question for the working group: should a profile or trust agreement be able to let an issuer omit actors without a marking that recipients can detect?  As defined here, an issuer marks any omission, and an introspection response that omits or filters actors returns `chain_complete: false`. ]]

# Issuing a Delegated Token {#issuance}

This section applies to every token that an AS issues under this profile, whatever the grant type.  [Token Exchange](#token-exchange-processing), [JWT Assertion Grants](#jwt-assertion-grants), and [Authorization Code and Refresh Token Grants](#delegated-token-issuance) define the inputs of each grant.

The AS MUST perform the following steps:

1.  Validate the inputs and any inbound chain ([Validating an Inbound Chain](#validate-inbound-chain)).
2.  Identify the actor: either a new actor that the request establishes or a chain that it carries forward ([Identifying the Actor](#identifying-actor)).
3.  Check that the actor may act for the subject ([Delegation Check](#delegation-check)).
4.  Construct the issued `act` claim ([Constructing the Issued Chain](#determine-output-chain)).
5.  Bind the token to the outermost actor's key where binding applies ([Presenter Binding](#delegated-pop-validation)).
6.  Determine the token's scope ([Effective Scope](#effective-scope)).
7.  Issue the token ([Token Contents](#common-issuance)).

The AS MUST validate an input before relying on its claims, and MUST complete every check before issuing a token.  Within these constraints, it can make the checks in any order that produces the same token or error; when several checks fail, [Token Endpoint Errors](#actor-profile-error-responses) determines which error it returns.

## Validating an Inbound Chain {#validate-inbound-chain}

An input that carries `act` is a carrier token.  The AS MUST reject an `act` claim in a `subject_token` or JWT assertion grant as an input-validation failure unless the AS implements a validation profile for that input type, in this document or a companion profile.  Recognizing the input's token type URI is not enough.

Before reading any actor claim, the AS MUST validate the carrier token under the rules for its type.  It MUST then reject the input as an input-validation failure if any of the following holds:

*  The outermost actor object lacks `sub` or `iss` ([Actor Object](#actor-object-structure)).
*  Local policy does not trust the carrier token's issuer to assert the outermost (`act.iss`, `act.sub`) pair.
*  The outermost actor identifies the subject ([Actor Identity](#profile-invariants)).
*  The chain exceeds the AS's depth limit ([Delegation Chains](#delegation-chains)).

An AS can establish trust in an issuer to assert an actor pair through:

*  federation metadata or trust-framework configuration for the `act.iss` context, such as {{OpenID.Federation}};
*  pre-registration of the pairs or identifier forms that the issuer may assert; or
*  bilateral or local policy.

The AS validates a chain that it recorded for a refresh token it issued by validating that refresh token, and does not repeat the checks above for that chain.  Local policy determines whether the AS rechecks issuer trust and its current depth limit; [Refresh Token Grant](#refresh-token-grant) gives those rechecks and their errors.

Inner actor objects are prior-actor context.  They are kept for audit and downstream use.  As {{Section 4.1 of RFC8693}} specifies, they are informational only: no AS or RS uses them in an access-control decision, including scope determination.

The carrier token's signature is the only endorsement of inner actor objects.  The AS MAY rely on the validated carrier token, and on its trust in that token's issuer, instead of validating each prior hop.  The AS MUST NOT treat prior-actor context as independently authenticated.

Structural rules, such as the actor object requirements, the depth limit, and any local limit on repeated identifiers, still apply to every actor object.  A revocation check for a prior delegation uses the AS's own issuance records or independently verifiable evidence, not nested `act` objects.

## Identifying the Actor {#identifying-actor}

A request can establish a new actor, carry an existing chain forward, or do neither.  Only the following establish a new actor:

*  in Token Exchange, a validated actor credential presented as `actor_token` ([Actor Tokens](#actor-tokens)), or the authenticated client on the `may_act` path ([Authorized Actor Claim](#may-act));
*  on another grant, an actor that an independent delegation basis identifies ([Authorization Code and Refresh Token Grants](#delegated-token-issuance)); or
*  a source that a companion profile defines ([Extension Points](#companion-profile-extensibility)).

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  A policy rule that serves as a basis can cover a class of acting parties.  In Token Exchange, a basis authorizes an actor only after a source of a new actor has established that actor.  Outside Token Exchange, a client registration MAY serve as an independent delegation basis only if it identifies one acting entity and the AS can derive the actor's identifier from the registration alone.  The AS then derives the actor's pair as [Actor Pair by Source](#actor-pair-sources) shows.

The following carry the inbound chain forward and establish no new actor:

*  Token Exchange presenter continuation ([Presenter Transitions](#token-exchange-presenter-model));
*  direct redemption of a JWT assertion grant that carries `act`;
*  the `refresh_token` grant; and
*  a grant type whose companion profile says so.

A token represents delegation only when a distinct actor is authorized to act for the subject.  When a request neither establishes a new actor nor carries a chain, the AS MUST NOT include `act`.  The AS MUST NOT treat a request as delegated, or make the OAuth client the actor, solely because `sub` differs from `client_id` or because no actor credential is present.

## Delegation Check {#delegation-check}

When the request establishes a new actor, the AS MUST confirm under local policy that the actor is authorized to act for the subject.  When the request carries a chain forward, the AS SHOULD evaluate the preserved relationship.  The AS MUST reject the request with `actor_unauthorized` if local policy prohibits the relationship or a required relationship cannot be confirmed.  On the `refresh_token` grant, it uses instead:

*  `invalid_grant` when the recorded delegation can no longer authorize any refresh under that grant, for example because a delegation or policy rule on which the grant depends has been revoked or removed; or
*  `invalid_scope` or `invalid_target` when the grant remains usable but the requested scope or resource is the reason for the rejection.

An AS with authoritative knowledge that a delegation has been revoked SHOULD refuse to issue a token that relies on it, including on continuation and refresh.  When AS policy requires a revocation check, the AS MUST make it wherever the delegation sits in the chain.  A required check that cannot complete leaves the relationship unconfirmed; a temporary failure is a server error ([Delegation Revocation](#delegation-revocation)).

A new actor is not distinct from the subject in either of these cases:

*  its (`act.iss`, `act.sub`) equals the (`iss`, `sub`) of the input that establishes the subject, in a namespace in which that pair is unique; or
*  [Identifier Reconciliation](#identifier-reconciliation), using any validated tenant context, establishes that the actor and the subject identify the same entity.

The AS MUST reject a request whose new actor is not distinct from the subject as an input-validation failure, rather than issue a token with or without `act`.

## Constructing the Issued Chain {#determine-output-chain}

The AS MUST construct the issued `act` claim from the first row that matches the request:

| Request | Issued `act` |
|---------|--------------|
| Establishes a new actor whose (`act.iss`, `act.sub`) exactly matches the inbound outermost actor's | The inbound chain, unchanged |
| Establishes any other new actor | A new outermost actor object, with any inbound chain nested beneath it |
| Carries an inbound chain forward | The inbound chain, unchanged |
| Neither | No `act` claim |
{: #output-chain-rules title="Issued act Claim by Request"}

A new actor that matches the inbound outermost actor only through a local mapping falls under the second row.

The AS MUST carry every inherited actor object and member unchanged, except as [Omitting Prior Actors](#omit-prior-actors) permits.  A chain, object, or member is unchanged when its parsed JSON value equals the original's, including every nested actor object and extension member; member order and whitespace can differ.

A new outermost actor object takes its (`act.iss`, `act.sub`) from the source that established the actor ([Actor Tokens](#actor-tokens)).  The AS MUST NOT give it a pair equal to the issued token's (`iss`, `sub`) when the two pairs identify different entities, because recipients would then infer no delegation.  [Actor Tokens](#actor-tokens) describes how an AS avoids this for an actor derived from a `client_id`.  When the source supplies no namespace that distinguishes the actor, the AS rejects the request with `actor_unauthorized`.

If adding a new outermost actor would exceed the AS's depth limit, the AS MUST reject the request with `invalid_request` rather than truncate the chain.  When adding a new outermost actor, an AS that also limits total depth MUST reject the request with `invalid_request` unless it establishes that the issued chain's total depth, including every hidden actor, is within its limit.  The AS MUST reject the request ([Token Endpoint Errors](#actor-profile-error-responses)) if it cannot produce the required chain for any other reason, including when a carried outermost actor would identify the issued token's subject.  This can happen, for example, when the AS translates `sub` or issues under a different `iss`.

## Presenter Binding {#delegated-pop-validation}

{{RFC9449}} and {{RFC8705}} define how proof of possession is presented and validated.  This profile adds rules for which key a delegated token is bound to and when the AS binds it.  A DPoP proof sent to the token endpoint does not need an `ath` claim, even when the request presents an access token as `subject_token`: {{Section 4.2 of RFC9449}} requires `ath` only in protected resource access.

In a delegated token, the top-level `cnf` claim ({{RFC7800}}) identifies the outermost actor's key or certificate.  With DPoP or mTLS, `cnf.jkt` or `cnf.x5t#S256`, respectively, MUST identify it.  A recipient MUST NOT treat a token that carries a top-level `cnf` claim as a bearer token solely because the recipient does not support the confirmation method.

A proof of possession shows that the requester holds a key, not whose key it is.  The AS MUST NOT bind a delegated token to a key or certificate that it has not established as the outermost actor's.  It establishes the key or certificate as the actor's only from one of the following:

*  a validated input or grant that already binds it to that actor, including a refresh token bound to a key or certificate that the AS established as that actor's when it issued the refresh token;
*  a confirmation key or certificate in the actor's validated credential;
*  authentication of a client that is that actor under [Identifier Reconciliation](#identifier-reconciliation), for a key or certificate that the client proves possession of in the same request;
*  on the authorization code grant, trusted authorization state that identifies the client as the actor, together with a code bound to the client's key through `dpop_jkt` or a DPoP proof on a pushed authorization request ({{Section 10 of RFC9449}}, including {{Section 10.1 of RFC9449}}), and a redemption proof for that key; or
*  a method that a companion profile defines.

A DPoP proof first presented when a code is redeemed, even with PKCE, shows possession of a key, not that the key is the actor's.  This requirement to establish the actor's key concerns the delegated token's `cnf`, not a refresh token's binding to the client that holds it ({{Section 5 of RFC9449}}).

A request asks for a sender-constrained token in any of these ways:

*  it carries a DPoP proof ({{RFC9449}});
*  it carries a proof under a mechanism that a deployment or companion profile defines for the output; or
*  no proof selects an output binding, and the client is registered for certificate-bound access tokens ({{RFC8705}}).

A DPoP proof whose key matches only an input's binding asks for binding only where the rules for that grant say so.  On a Token Exchange presenter rebind, such a proof does not ask for binding, but a proof whose key the AS establishes as the new actor's does, even when it also proves the input's binding.

Binding is required when the grant, a grant profile, or local policy requires it.  A grant profile that binds to a valid proof's key, as {{Section 9.11.1.1 of I-D.ietf-oauth-identity-assertion-authz-grant}} does for an ID-JAG, requires it.  On direct redemption of a JWT assertion grant without a top-level `cnf`, a request that asks for binding in any of the ways above also requires it.  Otherwise, registration for certificate-bound access tokens asks for binding but does not by itself require it ({{Section 3.4 of RFC8705}}).  A client registered for DPoP-bound access tokens sends a DPoP proof with every token request ({{Section 5.2 of RFC9449}}).

Token Exchange continuation follows [Presenter Transitions](#token-exchange-presenter-model).  For any other request, the proposed key is the key or certificate that the request asks the AS to bind.  If the request proposes none and binding is required, it is missing a required proof ([Token Endpoint Errors](#actor-profile-error-responses)).  Otherwise, the AS handles the proposed key or certificate as the following table shows:

| Proposed key or certificate | AS action |
|---|---|
| Established as the outermost actor's, and binding is asked for or required | MUST bind the token to it |
| Proposed but not established, and binding is required | MUST reject the request with `invalid_request`, even though the grant and any proof are valid |
| Not established, binding not required, for an access token | MAY issue a bearer access token |
| Not established, binding not required, for a token whose `token_type` is `N_A` ({{Section 2.2.1 of RFC8693}}) | MUST reject the request with `invalid_request` unless the output's specification explicitly permits an unbound output |
{: #output-binding-rules title="Binding by Proposed Key"}

The first row narrows the following:

*  {{Section 5 of RFC9449}}, which lets an AS issue an access token that is not DPoP-bound;
*  {{Sections 9.11.1.2.3 and 9.11.2.2 of I-D.ietf-oauth-identity-assertion-authz-grant}}, which let the AS choose either token type for an ID-JAG without `cnf`; and
*  {{Section 6 of I-D.parecki-oauth-jwt-dpop-grant}}, which lets the AS issue a bearer access token on `jwt-dpop` redemption.

A per-actor confirmation member such as `act.cnf` is extension data with no proof-of-possession semantics under this profile, and an inherited one can differ from the token's top-level `cnf` claim.

## Effective Scope {#effective-scope}

The issued scope MUST NOT exceed any ceiling that the input sets ([Subject Tokens](#subject-token-rules)).  The AS can reduce it further under local policy, including on the basis of the subject and the outermost actor.  When scope governs the request, the AS MUST reject the request:

*  with `invalid_scope`, if no scope remains before actor-based restrictions, or if it completes its evaluation without establishing the ceiling in the output's scope vocabulary; or
*  if only actor-based restrictions leave no scope, with `actor_unauthorized` when local policy bars the actor from acting for the subject at that resource altogether, and with `invalid_scope` when the actor may act there but none of the requested scope can be granted.

Scope governs a request unless the request and its input convey authority only in another form, such as `authorization_details` ({{RFC9396}}).  The grant profile or the specification of that form then defines how the AS evaluates and limits that authority, and the [Delegation Check](#delegation-check) applies either way.

A temporary failure that prevents the evaluation is a server error.

## Token Contents {#common-issuance}

The AS MUST NOT substitute a different subject.  It MUST NOT translate `sub` into another namespace unless local policy establishes that both identifiers refer to the same subject.  The AS vouches for an actor that it derives from an `actor_token`; the issued token alone does not show whether the `subject_token`'s issuer endorsed that actor.

When issuing a token under this profile, an issuer MUST NOT copy an unrecognized top-level claim from an input token unless a specification or local policy that it applies identifies the claim as one that issuers carry unchanged.  The issuer's signature covers a claim carried this way, but carrying it shows only that the claim was in an input token: it shows neither who originated the value nor that the issuer verified what the claim states.  A recipient that needs either relies on the specification that defines the claim, such as evidence that the claim itself carries.  [Constructing the Issued Chain](#determine-output-chain) governs how members within inherited actor objects are preserved.

Client identifiers MUST retain their client-identity meaning, and the AS MUST NOT rewrite `client_id` or `azp` to represent delegation.  A JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}); the AS MAY carry other inbound client identifiers where the output's specification or local policy permits.

On Token Exchange, the AS MUST issue the token for every requested `audience` and `resource` or reject the request with `invalid_target`, unless the output's specification permits a subset, as {{Section 4.3.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} does for ID-JAG resources.  This narrows {{Section 2.2.2 of RFC8693}}, which only recommends `invalid_target`.  Other grants follow {{Section 2.2 of RFC8707}}.

A delegated JWT access token is a JWT access token {{RFC9068}} that carries a conforming `act` claim.  A JWT assertion grant that the AS issues MUST be a JWT authorization grant {{RFC7523}} that carries a `jti` and, when the grant is sender-constrained, a top-level `cnf.jkt` ({{RFC9449}}) or `cnf.x5t#S256` ({{RFC8705}}).

# Token Exchange {#token-exchange-processing}

This section applies to a Token Exchange request ({{RFC8693}}) when both of the following hold:

*  this profile applies to it ([Applicability](#applicability)); and
*  it presents a `subject_token` or `actor_token` of a type defined in this section or in a companion profile that the AS implements.

This section does not change the processing of other requests.  The AS processes the request as [Issuing a Delegated Token](#issuance) specifies, with these Token Exchange specifics:

*  The AS validates each input under its rules below and establishes the state that the `subject_token` carries ([Subject Tokens](#subject-token-rules)).
*  A source of a new actor ([Identifying the Actor](#identifying-actor)) establishes a new actor; otherwise, the request carries the `subject_token`'s chain forward.
*  The AS selects one presenter transition ([Presenter Transitions](#token-exchange-presenter-model)).
*  The issued token's scope MUST NOT exceed the `subject_token`'s scope ceiling.

One request cannot carry DPoP proofs for two different keys ({{Section 4.3 of RFC9449}}).  A request might need them, for example to prove an input's binding and to bind the output to another key.  The AS MUST reject such a request with `invalid_request` unless a companion profile that it implements defines how to convey and validate both.

## Subject Tokens {#subject-token-rules}

| `subject_token` | Establishes | Continuation | Rebind | Scope ceiling |
|---|---|---|---|---|
| JWT assertion grant | `sub`, top-level `cnf`, `act` | Allowed | Prohibited if bound; otherwise allowed | Its `scope` claim when present, otherwise what its direct redemption would authorize |
| JWT access token | `sub`, top-level `cnf`, `act` | Allowed | Supersedes its binding | Its effective scope |
| ID Token | `sub` only | Not allowed | Allowed; no binding | The subject's authority under local policy, further limited to the `actor_token`'s scope when that token carries one |
| Refresh token | `sub`, recorded chain | Not allowed | Requires proof of its binding | Its authorized scope |
{: title="Subject Token Rules by Type"}

The AS MUST establish each item in the "Establishes" column, when present, from the validated token or, for a refresh token, from its trusted refresh-token state.  [Presenter Transitions](#token-exchange-presenter-model) defines continuation and rebind.

### JWT Assertion Grant {#jwt-assertion-grant-as-subject-token}

A JWT assertion grant uses `subject_token_type=urn:ietf:params:oauth:token-type:jwt` or a type that its grant profile defines, such as `urn:ietf:params:oauth:token-type:id-jag`.  The AS validates it as [JWT Assertion Grants](#jwt-assertion-grants) specifies, including its issuer check, with the Token Exchange error codes ([Token Endpoint Errors](#actor-profile-error-responses)).  The grant profile's redemption rules also apply, including on rebind.

For an ID-JAG, the following also apply:

*  The AS applies {{Section 4.4.1 of I-D.ietf-oauth-identity-assertion-authz-grant}}, including its `tenant`, `client_id`, and `resource` rules, and the issued token stays within the resources that the ID-JAG permits.
*  When the AS declines a requested `resource` that the ID-JAG permits, it uses `invalid_target`.
*  When the request names no `resource`, the AS can issue for a subset of the ID-JAG's resources.
*  Any other condition for which {{Section 4.4.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} gives `invalid_grant` or `access_denied` uses `invalid_request` ({{Section 2.2.2 of RFC8693}}).

### JWT Access Token {#jwt-access-token-as-subject-token}

A JWT access token uses `subject_token_type=urn:ietf:params:oauth:token-type:access_token`.  The AS validates it under {{Section 4 of RFC9068}}, and `nbf`, when present, under {{RFC7519}}; it requires the `sub` and `jti` claims of {{Section 2.2 of RFC9068}}.  [Validating an Inbound Chain](#validate-inbound-chain) gives the issuer-trust check for any chain that it carries.  The AS MUST reject the request with `invalid_request` unless a value of the token's `aud` identifies an audience that local policy permits the requester to use in a subject token from that issuer.  The AS MUST NOT reject the token solely because `aud` omits the AS's token endpoint.

### ID Token {#id-tokens}

An OpenID Connect ID Token {{OpenID.Core}} uses `subject_token_type=urn:ietf:params:oauth:token-type:id_token`.  The AS validates it per {{OpenID.Core}}.  The AS MUST reject the request with `invalid_request` unless the client is authenticated and a value of the ID Token's `aud` identifies it under [Identifier Reconciliation](#identifier-reconciliation), as {{Section 4.3.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} requires for an ID-JAG.  The AS MUST reject an ID Token that carries `act` with `invalid_request`.

### Refresh Token {#refresh-tokens}

A refresh token uses `subject_token_type=urn:ietf:params:oauth:token-type:refresh_token`.  The AS MUST validate it, and obtain its subject, authorized scope, and any chain recorded for its grant, from trusted refresh-token state, such as its token store or state that it integrity-protected for its own use within the token.  An expired, revoked, or otherwise invalid refresh token fails validation, and a valid signature alone is not enough.  The recorded chain is the inbound chain, and the AS MUST carry any omission marking recorded with it into the issued token, except as [Omitting Prior Actors](#omit-prior-actors) permits.

The AS MUST NOT treat a refresh token as a portable cross-domain delegation artifact: it MUST NOT accept a refresh token that another AS issued, and MUST NOT accept one as `actor_token`.  The AS MUST reject the request with `invalid_request` unless the requester may use the refresh token under its client binding, sender constraint, rotation, and cross-client presentation policy.

## Actor Tokens {#actor-tokens}

For every `actor_token` type, including one that a companion profile defines:

1.  The credential MUST identify the new actor in its top-level `sub`.
2.  The AS MUST reject an `actor_token` that carries `act` with `invalid_request`.
3.  After validating the credential, the AS MUST derive the new outermost (`act.iss`, `act.sub`) from it as [Actor Pair by Source](#actor-pair-sources) shows.
4.  The AS MUST validate any proof that the credential's type or its top-level `cnf` requires, whether or not the issued token is sender-constrained.
5.  When the `subject_token` carries a chain, local policy MAY require the new actor to identify the same entity as the inbound outermost actor.  The AS MUST reject the request with `invalid_request` when such a policy applies and [Identifier Reconciliation](#identifier-reconciliation) cannot establish it.

The AS MUST also derive the pair as the following table shows for the client on the `may_act` path ([Authorized Actor Claim](#may-act)) and for a client that an independent delegation basis identifies as the actor ([Authorization Code Grant](#authorization-code-grant)).

| Source of the actor | `act.sub` | `act.iss` |
|---|---|---|
| JWT client assertion | Its `sub`, which is the client's `client_id` | The issuer identifier of the AS at which the client is registered, or that AS's client-namespace identifier where the rules below require one |
| Client on the `may_act` path, or identified as the actor by a delegation basis | The client's `client_id` | As for a JWT client assertion |
| JWT access token | Its `sub` | Its `iss`, or a tenant-namespace identifier where its issuer scopes `sub` by tenant (below) |
| A type that a companion profile defines | As that profile specifies | As that profile specifies |
{: #actor-pair-sources title="Actor Pair by Source"}

A pair that the AS derives from a `client_id` MUST identify one actor across every tenant that the AS serves.  The AS sets `act.iss` for such a pair to a stable identifier of its client namespace, instead of its issuer identifier, in either of these cases:

*  its client identifiers are unique only within a tenant, in which case the client namespace is that tenant's client namespace; or
*  a pair using its issuer identifier could equal the (`iss`, `sub`) of a different entity in a token it issues, as when its client and user registries can contain the same identifier.

The AS uses that stable client-namespace identifier for the client consistently, not only when a collision occurs, so that one actor has one pair.  An AS that needs a stable client-namespace identifier and has none MUST reject with `actor_unauthorized` a request that requires the client as actor.  A pair that the AS derives from a client's `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).

When several actors share one client registration, each actor SHOULD present an actor credential that names it, such as a JWT access token issued to it, so that each has a distinct (`act.iss`, `act.sub`).  A JWT client assertion or the `may_act` path names only the shared client.

A credential whose issuer scopes `sub` by tenant, such as a JWT access token from a multi-tenant AS, establishes a new actor only when validated tenant context identifies the issuer's tenant namespace in which `sub` is unique.  The AS then keeps the credential's `sub` as `act.sub` and sets `act.iss` to a stable identifier of that tenant namespace, such as a tenant-specific issuer identifier that the credential's issuer defines.  Without such context, the AS MUST reject the request with `invalid_request`.

A JWT access token uses `actor_token_type=urn:ietf:params:oauth:token-type:access_token`.  A client assertion {{RFC7523}} uses `actor_token_type=urn:ietf:params:oauth:token-type:jwt`, which a companion profile can also use for another credential.  A JWT `actor_token` is a client assertion in either of these cases:

*  it is also the request's `client_assertion`, of type `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`, and its `sub` equals the authenticating client's `client_id`; or
*  its `iss` and `sub` both equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).

The AS MUST reject the request with `invalid_request` unless exactly one credential type that it supports applies.

### JWT Client Assertion {#jwt-client-assertion-as-actor-token}

A JWT client assertion makes the OAuth client itself the actor.  Its `sub` and `iss` are the client's `client_id` ({{Section 3 of RFC7523}}, {{Section 5.2 of RFC7521}}), and the client signs it with its private key.  The AS validates it per {{RFC7523}} and MUST verify the following:

*  its `iss` is a client registered with the AS;
*  its `sub` equals that client's `client_id`; and
*  local policy permits that client's assertion as an actor credential.

If any check fails, or a client assertion that is not also the request's `client_assertion` fails validation, the AS MUST reject the request with `invalid_request`.  If client authentication fails, including when the same assertion is also the `actor_token`, the AS MUST reject the request with `invalid_client` ({{Section 5.2 of RFC6749}}).

A client can present one assertion as both `client_assertion` and `actor_token`.  The AS MAY then derive the actor from the client authentication it already performed; the checks above still apply, and the AS MUST NOT reject the `actor_token` as a replay of the `client_assertion`.  A client that authenticates another way can present a separate client assertion naming itself.

### JWT Access Token as Actor Credential {#jwt-access-token-as-actor-token}

A JWT access token without `act` makes a service or workload the actor.  The AS validates it under {{RFC9068}}, and local policy MUST trust its issuer for the actor's identity.  The AS MUST reject the request with `invalid_request` unless a value of the token's `aud` identifies an audience that the AS accepts for actor credentials.  The AS MUST NOT reject the token solely because `aud` omits the AS's token endpoint.  A token without a top-level `cnf` is acceptable only when its `sub` identifies the authenticated client under [Identifier Reconciliation](#identifier-reconciliation); otherwise, the AS MUST reject the request with `invalid_request`.

## Authorized Actor Claim {#may-act}

A `may_act` claim ({{Section 4.4 of RFC8693}}) in a validated `subject_token` MAY satisfy the delegation check ([Delegation Check](#delegation-check)) for an actor established by other means, without a separately registered grant.  The AS MUST NOT copy `may_act` into any issued token.  A `may_act` claim is usable only when both of the following hold:

1.  Local policy trusts the `subject_token`'s issuer to assert `may_act` for the subject.
2.  The claim's canonical identifier matches the actor under [Identifier Reconciliation](#identifier-reconciliation), using the `subject_token`'s validated tenant context, if any.

The claim's canonical identifier is:

*  (`may_act.iss`, `may_act.sub`) when `may_act` carries `iss`;
*  (`subject_token.iss`, `may_act.sub`) when only the `subject_token` carries `iss`; or
*  none, when neither carries `iss`.

If `may_act.iss` is present but not a valid StringOrURI, the AS MUST NOT use the claim and MUST NOT fall back to the `subject_token`'s `iss`.

With an `actor_token`, a `may_act` claim that is absent or unusable leaves the delegation check to another independent delegation basis.  Without an `actor_token` or another source of a new actor ([Identifying the Actor](#identifying-actor)), the AS decides as follows:

1.  When continuation is available ([Presenter Transitions](#token-exchange-presenter-model)), the `subject_token` carries a validated chain, and the request meets the continuation evidence, the AS MUST apply continuation, even when `may_act` names the client.
2.  Otherwise, local policy decides whether the request requires the authenticated client to become a new actor, for example because that client may obtain tokens for the subject only as a delegate.  If the request requires the authenticated client to become a new actor, the AS MUST reject the request with `actor_unauthorized` unless the client is a confidential client and the `subject_token` carries a usable `may_act` claim.  If the request does not, the AS can still use the `may_act` path when the claim is usable; a request that requires no new actor is not rejected merely because its `subject_token` carries `may_act`.
3.  On the `may_act` path, where the authenticated client becomes the new actor through a usable `may_act` claim, the requesting client MUST be a confidential client that authenticated in the request.  It becomes the new actor and presenter: `act.sub` is its `client_id`, and `act.iss` follows [Actor Pair by Source](#actor-pair-sources).

## Presenter Transitions {#token-exchange-presenter-model}

A Token Exchange is delegated when it establishes a new actor or carries an inbound chain.

For a non-delegated exchange, the AS applies {{RFC8693}} and local policy, and the requester MUST prove possession of any top-level binding of the `subject_token`.  The AS MUST reject a non-delegated exchange with `actor_unauthorized` if it knows that AS policy, the client's registration, or resource policy requires delegation for the request.  It MUST NOT waive that requirement because the client uses a different grant type.  The AS MAY also reject a non-delegated exchange with `actor_unauthorized` for other actor-policy reasons.

For a delegated exchange, the AS MUST apply exactly one transition from the following table, and MUST reject a request that meets none with `invalid_request`, except a request that [Authorized Actor Claim](#may-act) rejects with `actor_unauthorized`.  Continuation is available only for a `subject_token` whose type allows it ([Subject Tokens](#subject-token-rules)) and only when no new actor is established.  A request that establishes exactly the inbound outermost actor's (`act.iss`, `act.sub`) is a rebind.

| Transition | Evidence | Issued token's presenter and binding |
|---|---|---|
| Bound continuation | The requester MUST prove possession of the `subject_token`'s top-level binding. | The same presenter; a sender-constrained output keeps that binding. |
| Bearer continuation | The `subject_token` has no top-level binding, and the authenticated requester matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation). | The same presenter, unbound.  If binding is required, or the output's `token_type` is `N_A` and its specification does not explicitly permit an unbound output, the AS MUST reject the request with `invalid_request`. |
| Rebind | A source of a new actor ([Identifying the Actor](#identifying-actor)) establishes the new presenter, and the `subject_token`'s type permits rebind.  The AS MUST validate any presenter proof that the deployment requires, even for an unbound output. | The new presenter, bound as [Presenter Binding](#delegated-pop-validation) specifies.  For a sender-constrained output, the AS MUST verify the new presenter's proof under the output binding mechanism. |
{: #presenter-transitions title="Presenter Transitions"}

On bound continuation, the AS MAY issue an unbound token only when local policy permits removing the binding and the grant, request, and output rules permit an unbound token.

On rebind, if the `subject_token`'s type lets rebind supersede its binding, that binding needs no proof from the prior presenter; a companion profile states this for the types it defines.  The requester still meets the type's conditions for using the token, such as a refresh token's sender constraint.  A bearer input, an ID Token, or a refresh token can yield a bound token on rebind.

When a check on the actor, its proof, or the delegation fails, the AS MUST NOT issue a non-delegated token instead if the request does any of the following:

*  presents an `actor_token`, or another credential or parameter that a companion profile defines to establish a new actor;
*  carries an inbound chain; or
*  requires the client to become a new actor.

# JWT Assertion Grants {#jwt-assertion-grants}

A JWT assertion grant is a JWT authorization grant ({{RFC7521}}, {{RFC7523}}), such as an ID-JAG {{I-D.ietf-oauth-identity-assertion-authz-grant}}.  When this profile applies ([Applicability](#applicability)), this section applies to a JWT assertion grant that carries `act` and that an AS redeems directly, and to one that an AS receives as a Token Exchange `subject_token`.  Direct redemption uses the `jwt-bearer` grant type ({{RFC7523}}) or, for a DPoP-bound grant, the `jwt-dpop` grant type ({{I-D.parecki-oauth-jwt-dpop-grant}}).  Actor claims in client authentication assertions are outside the scope of this document.

## Validating the Assertion {#jwt-assertion-grants-processing}

The AS validates the assertion per {{Section 3 of RFC7523}}.  The `jti` claim is REQUIRED, although {{RFC7523}} makes it optional.  The grant profile defines rules that distinguish a JWT assertion grant from other JWTs ({{Section 3.12 of RFC8725}}), such as the `typ` value `oauth-id-jag+jwt` of an ID-JAG.  Absent a grant profile, the AS's agreement with the issuer defines those rules.  The AS MUST recognize a JWT assertion grant by those rules.

## Delegation in the Assertion {#grant-delegation}

When the assertion carries `act`, the AS validates the chain with the assertion as the carrier token ([Validating an Inbound Chain](#validate-inbound-chain)).  The AS MUST also verify that local policy trusts the assertion's `iss` to assert this delegation, from `sub` to the outermost actor, within the scope of its trust agreement.  If local policy does not, the AS MUST reject the request with `invalid_grant`.

The [Delegation Check](#delegation-check) separately decides whether the AS itself permits the outermost actor to act for the subject; its denial uses `actor_unauthorized`.  On direct redemption of an ID-JAG, the conditions for which {{Section 4.4.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} gives `access_denied` (an end user or client that the AS does not authorize) keep that code.

An assertion is self-issued when its `iss` identifies the same entity as its outermost (`act.iss`, `act.sub`).  Because `act.sub` is scoped by `act.iss`, the AS decides this from trusted issuer and namespace information; `iss` equal to `act.iss`, or string equality of `iss` and `act.sub`, is not enough.  The AS MUST reject a self-issued assertion with `invalid_grant` unless both of the following hold:

*  another specification or local policy enables self-issued grants; and
*  an independent delegation basis other than the assertion establishes that the outermost actor may act for `sub`.

An AS that accepts self-issued JWT assertion grants MUST accept them only within its own trust domain.  Accepting a self-issued assertion is outside the interoperable scope of this document ([Self-Issued Grants](#security-self-issued-grants)).

Direct redemption carries the assertion's chain forward ([Identifying the Actor](#identifying-actor)).  If the assertion carries no top-level `cnf`, the AS MUST reject a direct redemption as an input-validation failure unless one of the following holds:

*  the authenticated client matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation); or
*  the assertion names that client as an authorized redeemer under its grant profile, as an ID-JAG's `client_id` claim does ({{Section 4.4.1 of I-D.ietf-oauth-identity-assertion-authz-grant}}).

The grant profile's client-binding rules also apply.  Naming a client as a redeemer authorizes it to redeem the grant, not to act as the grant's actor.  The designation alone does not establish that the client may continue as the actor in Token Exchange.  A binding request on direct redemption fails with `invalid_request` unless the AS has independent evidence that the key is the actor's ([Presenter Binding](#delegated-pop-validation)).  When the actor identifier and the client registration identify the same entity, a trusted mapping ([Identifier Reconciliation](#identifier-reconciliation)) makes the client the actor.

An assertion is pre-chained when its actor object contains a nested `act`, or when an omission marking that the AS recognizes shows that prior actors were omitted.  An AS that does not accept pre-chained assertions MUST reject one with `invalid_grant`.

## Grant Binding and Replay {#grant-binding-replay}

When the grant profile or local policy requires a DPoP- or mTLS-bound grant, the assertion MUST carry `cnf.jkt` or `cnf.x5t#S256`, respectively; otherwise, the AS rejects the request with `invalid_grant`.

When the assertion carries `cnf.jkt` or `cnf.x5t#S256`, the AS MUST verify the request's proof against that member as the issuer set it and MUST NOT substitute a locally registered key or certificate.  The AS MUST reject a request whose required proof is missing or does not match: with `invalid_grant` for a mismatch and with the missing-proof error of [Token Endpoint Errors](#actor-profile-error-responses) for a missing proof.  For DPoP, the AS validates the proof as {{I-D.parecki-oauth-jwt-dpop-grant}} and {{RFC9449}} specify for the grant type in use.

A certificate-bound assertion is redeemed with `jwt-bearer` ({{Section 9.11.2.2 of I-D.ietf-oauth-identity-assertion-authz-grant}}).  An issuer SHOULD therefore issue a certificate-bound assertion only for an AS that it knows enforces the assertion's certificate binding on every enabled path that accepts the assertion.  Support for mTLS client authentication alone does not show that; a trust agreement or explicit configuration can.

An assertion is single-use if either of the following holds:

*  the AS does not enforce a grant-level sender constraint for it, that is, it does not validate the request's proof against the assertion's top-level `cnf` (a proof used only for client authentication or to bind the issued token does not count); or
*  it is self-issued, and the specification that enables it does not expressly permit repeated redemption; local policy that enables self-issued grants does not by itself permit it.

Either condition makes an assertion single-use even when it is an ID-JAG that {{Section 4.4.4 of I-D.ietf-oauth-identity-assertion-authz-grant}} would let a client re-submit.

The AS has accepted an assertion's validated (`iss`, `jti`) pair once it has issued a token for that assertion; a request that fails does not consume the pair, and concurrent requests cannot both consume a single-use pair.  While a single-use assertion remains acceptable, including any allowed clock skew, the AS MUST reject it with `invalid_grant` if it has already accepted its pair.  Reuse of any other assertion requires validating its binding on each redemption and remains subject to the grant profile's single-use rules.

# Authorization Code and Refresh Token Grants {#delegated-token-issuance}

## Authorization Code Grant {#authorization-code-grant}

On the authorization code grant, an independent delegation basis can be authorization state, consent, a client registration, or a policy rule.  When such a basis establishes that the OAuth client acts as a distinct actor for the resource owner, the issued token represents delegation and carries `act` ([Issuing a Delegated Token](#issuance)), regardless of the requested scope.  That client is the actor, and its pair follows [Actor Pair by Source](#actor-pair-sources).

A DPoP proof that redeems a code bound to its key ({{Section 10 of RFC9449}}) asks for a DPoP-bound access token.

## Refresh Token Grant {#refresh-token-grant}

An AS that issues a refresh token together with a token carrying `act` MUST record that chain, with any omission marking, as part of the grant.  On the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the recorded chain and marking into the refreshed token unchanged, or reject the request.  It MUST NOT omit actors.  Expiry of a token that carried the chain does not affect the request.

Local policy decides whether the AS rechecks that it still trusts the issuer that asserted the recorded outermost actor's pair, and that the chain is within its current depth limit.  A failed recheck makes the refresh token unusable: the AS uses `invalid_grant` on the `refresh_token` grant and `invalid_request` on Token Exchange.  A temporary failure that prevents a recheck is a server error.

The check that a carried outermost actor does not identify the issued token's subject still applies ([Constructing the Issued Chain](#determine-output-chain)).  The AS evaluates the carried relationship as [Delegation Check](#delegation-check) specifies, with the errors that section gives for this grant.

On the `refresh_token` grant, a DPoP proof asks for a DPoP-bound access token ({{Section 5 of RFC9449}}), including a proof that also proves the refresh token's binding.

# Resource Server Processing {#resource-server-processing}

## Validating a Delegated Request {#validating-delegated-requests}

An RS evaluates a JWT access token as delegated when the token carries `act` or the request is subject to a delegated-access requirement.  A token without `act` can serve a request without such a requirement as a non-delegated request, even at a resource that advertises `actor_profile_required: true`.

When it evaluates a token as delegated, the RS MUST:

1.  Validate the token under {{Section 4 of RFC9068}}, and `nbf`, when present, under {{RFC7519}}.  Validate a `cnf.jkt` binding under {{Section 7 of RFC9449}} and a `cnf.x5t#S256` binding under {{Section 3 of RFC8705}}.  Verify that the issuer is trusted for the claims that the token carries.  For a conforming outermost actor, that includes its (`act.iss`, `act.sub`) pair, as [Validating an Inbound Chain](#validate-inbound-chain) requires of an AS; for an actor object processed under local rules, local policy decides that trust.
2.  Reject a token without `act` or with more visible hops than the RS's depth limit, and apply the completeness and total-depth rules of [Delegation Chains](#delegation-chains) that the RS's policy requires.  Where conformance is required ([Applicability](#applicability)), apply [Actor Object](#actor-object-structure) to every visible actor object; otherwise, the RS MAY process a nonconforming `act` under local rules without inferring semantics for absent claims.
3.  Reject the token if a conforming outermost actor identifies the subject ([Actor Identity](#profile-invariants)).  When local policy expects `client_id` or `azp` to identify the actor, [Identifier Reconciliation](#identifier-reconciliation) applies.
4.  For a conforming outermost actor, apply [Actor Authorization](#actor-authorization).

The RS MUST treat a token without a top-level `cnf` claim as a bearer token even if the request carries a DPoP proof.  A token whose `cnf` carries only confirmation methods that the RS does not support fails validation.

The RS MUST respond to each of the following failures as the table specifies, and MUST NOT use `insufficient_scope` for an actor-policy denial.

| Failure | Response |
|---------|----------|
| Invalid token; missing actor information that this profile requires; a conforming outermost actor that identifies the subject; an issuer not trusted for the outermost actor's pair; an unacceptable incomplete chain; a completed check that fails to establish required completeness or total depth; excessive depth; certificate mismatch | HTTP 401, `invalid_token` |
| DPoP proof validation failure for a `cnf.jkt`-bound token | HTTP 401 per {{Section 7 of RFC9449}} |
| The token lacks the scope that the operation requires | HTTP 403, `insufficient_scope` ({{Section 3.1 of RFC6750}}) |
| Any scope requirement for the operation is satisfied, and a required identifier reconciliation concludes without establishing that two identifiers identify the same entity | HTTP 403, `actor_unauthorized` |
| Any scope requirement for the operation is satisfied, the subject has the operation's authority, and the actor check concludes without establishing that the actor may exercise it for the subject, including when the RS does not accept the token's scope as evidence for that pair | HTTP 403, `actor_unauthorized` |
| A temporary failure, such as an unavailable policy, mapping, or evidence service, that prevents reconciliation, a completeness or total-depth check, or the subject or actor check from reaching a decision | A server error (HTTP 5xx), so that the client can retry |
{: title="Resource Server Error Responses"}

Outside its trust domain, the RS MUST NOT reveal actor-specific reasons for a rejection beyond the error code, including in `error_description`.

## Actor Authorization {#actor-authorization}

Accepting a request as delegated under this profile requires a conforming outermost actor; an RS that accepts a token whose `act` lacks `iss` does so outside this profile.

For every request that it accepts as delegated under this profile, the RS MUST establish both of the following:

*  the subject has authority for the operation; and
*  the outermost actor, identified by its (`act.iss`, `act.sub`) pair, may exercise that authority for the subject.

If either check fails or cannot be completed, the RS MUST reject the request:

*  with the response that [Validating a Delegated Request](#validating-delegated-requests) gives for that failure; or
*  for a subject failure not listed there, as it would reject a non-delegated request.

The RS can base the actor check on a delegation registered for the pair, or on the token's `scope` when it trusts the issuer to grant that scope for the subject and actor together.

## Token Introspection {#token-introspection}

When an RS uses token introspection ({{RFC7662}}) for delegated tokens, the AS MUST return the actor information that the RS needs to process the token as it would the equivalent JWT.  For an active delegated token, the response contains:

*  `sub`: REQUIRED.  The subject.
*  `act`: REQUIRED.  The actor object, structured as in the JWT form ([Actor Object](#actor-object-structure)).
*  `scope`: REQUIRED when the token has a scope.  The token's effective scope.
*  `iss`: REQUIRED when the AS has a stable issuer identifier.
*  `cnf`: REQUIRED for a sender-constrained token, as {{Section 6.2 of RFC9449}} and {{Section 3.2 of RFC8705}} specify.
*  `chain_complete`: OPTIONAL.  `true` asserts that the returned chain is complete, and `false` that actors were omitted or filtered.

The AS MUST return the chain as issued, except that it MAY filter inner actors under local privacy policy.

The AS MUST return `"chain_complete": false` when it filters actors or knows that the chain omits actors ([Omitting Prior Actors](#omit-prior-actors)).  When it knows of an omission, it MUST also return the marking that the permitting profile or agreement defines, so that the RS can tell issuer omission from filtering.  The AS MAY return `"chain_complete": true` only when it has established that the chain was complete when issued and that the response includes every actor in it.  In every other case, it MUST omit the member.

A `chain_complete` value of `false` leaves the subject and the outermost actor available for authorization.  When an active response carries `chain_complete`, with either value, but not `act`, the RS MUST reject the token with HTTP 401 and `invalid_token`.  An active response with neither member can still serve a request that has no delegated-access requirement.  An introspecting RS MUST process the response as it would the equivalent JWT ([Validating a Delegated Request](#validating-delegated-requests)), including [Actor Authorization](#actor-authorization).

For a revoked delegated token, the response is `"active": false` ({{Section 2.2 of RFC7662}}) and MUST NOT include `act`.

# Token Endpoint Errors {#actor-profile-error-responses}

An AS that rejects a request for a reason that this profile defines MUST use the error codes of this section and construct the response per {{Section 5.2 of RFC6749}}.  A rule that names an error code gives the code for that failure.  The exception is Token Exchange, which uses `invalid_request` wherever this document or a grant profile gives `invalid_grant` for a JWT assertion grant.

An input-validation failure uses the code that the following table gives for the grant type.  Input-validation failures include:

*  an invalid or policy-unacceptable input;
*  a missing required claim or an invalid actor object;
*  an inbound chain that exceeds the depth limit;
*  a failed identifier reconciliation that processing requires, other than the `may_act` match;
*  a valid proof whose key does not match the binding that it is meant to prove; and
*  an inbound chain that cannot be carried into the issued token, except a recorded chain on the `refresh_token` grant.

| Grant type | Input-validation error |
|---|---|
| Token Exchange | `invalid_request` |
| `jwt-bearer`, `jwt-dpop` | `invalid_grant` |
| Authorization code | `invalid_request`; `invalid_grant` for an invalid, expired, or revoked code |
| `refresh_token` | `invalid_request`; `invalid_grant` for an invalid, expired, or revoked refresh token, for one that its recorded chain makes unusable (a failed recheck or a recorded chain that the AS cannot carry), or for one whose recorded delegation can no longer authorize any refresh ([Delegation Check](#delegation-check)) |
| Companion-defined | The code that the companion profile gives, otherwise `invalid_request` |
{: #iv-errors title="Input-Validation Errors by Grant Type"}

These codes follow {{Section 2.2.2 of RFC8693}}, {{Section 3.1 of RFC7523}}, {{Section 5 of I-D.parecki-oauth-jwt-dpop-grant}}, and {{Section 5.2 of RFC6749}}.

An invalid proof uses its mechanism's code, such as `invalid_dpop_proof`, or `use_dpop_nonce` for a nonce challenge ({{Sections 5 and 8 of RFC9449}}); otherwise, it is an input-validation failure.

When a request requires a DPoP proof and none is present, the AS uses `invalid_dpop_proof`, or `use_dpop_nonce` with a `DPoP-Nonce` header when a nonce is required, on every grant type, including `jwt-dpop` ({{Section 5 of I-D.parecki-oauth-jwt-dpop-grant}}).  Any other missing required proof, including one that [Presenter Binding](#delegated-pop-validation) identifies, is an input-validation failure unless the required mechanism defines a missing-proof code.  On direct redemption of an ID-JAG, a missing proof instead uses `invalid_grant` in either of these cases:

*  the ID-JAG carries `cnf.jkt` ({{Section 9.11.1.2.2 of I-D.ietf-oauth-identity-assertion-authz-grant}}); or
*  the ID-JAG carries no `cnf`, and binding is required ({{Sections 9.11.1.2.4 and 9.11.2.2 of I-D.ietf-oauth-identity-assertion-authz-grant}}).

An AS that supports `jwt-dpop` rejects a DPoP-bound JWT assertion grant presented with the `jwt-bearer` grant type with `invalid_grant`, whether or not the request carries a DPoP proof ({{Section 5.2 of I-D.parecki-oauth-jwt-dpop-grant}}).

[[ Note to the working group: Section 9.11.1.2.2 of ID-JAG and Section 5 of the JWT-DPoP grant draft require different errors for a missing proof on direct redemption of a DPoP-bound ID-JAG.  This document follows ID-JAG until the two align. ]]

An actor-authorization denial uses `actor_unauthorized`, an extension error that {{Section 2.2.2 of RFC8693}} permits.  A temporary failure, such as an unavailable token store or revocation service, is a server error (HTTP 5xx), so that the client retries rather than discards its grant.

When several checks fail, the AS returns an error from the first of these groups that applies, whatever order it makes the checks in:

1.  Client-authentication and proof-mechanism errors.
2.  Input-validation errors, `invalid_grant` for a refresh token that its recorded chain or recorded delegation makes unusable, and other `invalid_request` errors.  Within this group, the AS returns the error for an output key that it cannot establish as the outermost actor's only when no other error in the group applies.
3.  `invalid_target`, `actor_unauthorized`, `invalid_scope`, and, on direct redemption of an ID-JAG, `access_denied`, among which it can return any that applies.

# Metadata {#metadata-and-discovery}

## Authorization Server Metadata {#authorization-server-metadata}

`authorization_grant_profiles_supported`:
: OPTIONAL.  The AS metadata ({{RFC8414}}) array that {{I-D.ietf-oauth-identity-assertion-authz-grant}} defines.  An AS that processes JWT assertion grants carrying `act` under this profile SHOULD include `urn:ietf:params:oauth:grant-profile:actor-profile`.  The value advertises the processing of [JWT Assertion Grants](#jwt-assertion-grants) on the paths where the AS applies this profile, not the grant types it accepts.  An AS that advertises it MUST list in `grant_types_supported` each grant type it accepts for direct redemption of such grants: `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:jwt-dpop` ({{Section 5.2 of I-D.parecki-oauth-jwt-dpop-grant}}), or both.

`actor_profile_token_exchange`:
: OPTIONAL.  A JSON object that advertises the Token Exchange inputs and outputs that the AS accepts in requests to which this profile can apply.  When the parameter is absent, the AS makes no claim about Token Exchange support under this profile.  Its members are OPTIONAL JSON arrays of token type URIs:

  *  `subject_token_types_supported`: values of `subject_token_type`.  This document uses `urn:ietf:params:oauth:token-type:jwt`, `urn:ietf:params:oauth:token-type:id-jag`, `urn:ietf:params:oauth:token-type:access_token`, `urn:ietf:params:oauth:token-type:id_token`, and `urn:ietf:params:oauth:token-type:refresh_token`.
  *  `actor_token_types_supported`: values of `actor_token_type`.  This document uses `urn:ietf:params:oauth:token-type:jwt` and `urn:ietf:params:oauth:token-type:access_token`.
  *  `requested_token_types_supported`: values of `requested_token_type`.  This document uses `urn:ietf:params:oauth:token-type:access_token`, `urn:ietf:params:oauth:token-type:jwt`, and `urn:ietf:params:oauth:token-type:id-jag`.

  Companion profiles can add values ([Extension Points](#companion-profile-extensibility)).

## Protected Resource Metadata {#protected-resource-metadata}

`actor_profile_required`:
: OPTIONAL.  A Protected Resource Metadata ({{RFC9728}}) boolean indicating that delegated access to the resource requires actor information conforming to this profile.  A value of `false`, or an absent parameter, makes no such claim.  The value applies to the whole resource; an RS whose requirement depends on the path MAY advertise `true` as a conservative signal.  An RS that expects delegated requests to carry conforming actor information SHOULD advertise `true`.

When an AS knows, from configuration or this metadata, that a resource requires conformance, it MUST reject with `invalid_target` a request that would produce a nonconforming delegated token for that resource.  The exception is an opaque access token for which a documented introspection path, not inferred from this parameter, provides equivalent actor information ([Token Introspection](#token-introspection)).

Metadata does not guarantee that a particular request, or every combination of advertised capabilities, is accepted.

The following is an example of Protected Resource Metadata for a resource that requires conforming actor information:

~~~json
{
  "resource": "https://api.travel-provider.example",
  "authorization_servers": ["https://as.travel-provider.example"],
  "actor_profile_required": true
}
~~~

# Extension Points {#companion-profile-extensibility}

A companion profile MAY define top-level claims, metadata parameters, and introspection response members that apply only to tokens that conform to this profile or to introspection responses for delegated opaque access tokens.  It MAY also define input and output token types, grant types, sources of a new actor, and methods that establish a key as the actor's.  For each, it MUST specify the following:

| Extension | The companion profile specifies |
|---|---|
| Input type | How an issuer recognizes it unambiguously ({{Section 3.12 of RFC8725}}), including when other types share its token type URI; its validation; its issuer check, or that it has none; its replay protection, or that it has none; whether a proof of its binding also asks for a bound output; and, for an `actor_token`, how exactly one credential type applies and how the validated credential yields (`act.iss`, `act.sub`) |
| `subject_token` type | The input-type items; its row of [Subject Tokens](#subject-token-rules); whether rebind is prohibited, requires proof of the input's binding, or supersedes it; and, if rebind requires proofs of both the input's binding and a different output key, how both are conveyed and validated, or that the profile excludes that case |
| Grant type | The input-type items; its input-validation error; and whether redemption carries the chain forward or can establish a new actor |
| Output type | That its issuers follow [Issuing a Delegated Token](#issuance); where `act` and the binding appear; how recipients identify its issuer and validate its binding; and whether an unbound output is permitted |
| Source of a new actor | The requests to which it applies; how it authenticates the actor, sets (`act.iss`, `act.sub`), and proves the new presenter |
| Actor-key method | The requests to which it applies, and how the issuer verifies that the key is the actor's |
{: title="Companion Profile Obligations"}

A companion profile MUST preserve the meanings of `sub`, the (`act.iss`, `act.sub`) pair, the order of the nested chain, and the top-level `cnf` claim.  It MUST NOT treat `act.iss`, nested `act` objects, or `cnf` as independently trusted evidence about prior hops.

A companion profile that defines data aligned to the visible chain MUST specify the following:

*  the alignment;
*  the behavior when coverage is partial; and
*  the behavior when filtering or omission hides part of the chain.

A companion profile that defines a top-level claim MUST specify the following:

*  whether an issuer carries the claim unchanged, recomputes it, or omits it when issuing from an input that carries it; and
*  how recipients process a token or introspection response from which the claim is absent.

An implementation of this document alone MUST ignore claims, metadata parameters, and introspection response members that it does not recognize, unless another specification or local policy defines them.

# Security Considerations

## Forged Actor Claims {#delegation-chain-integrity}

An attacker who can inject or forge `act` claims can impersonate any actor and exercise a subject's authority.  Recipients therefore validate the token and trust its issuer before reading actor claims ([Validating an Inbound Chain](#validate-inbound-chain), [Validating a Delegated Request](#validating-delegated-requests)).  An AS that grants actors from another domain the same rights as its own, without an explicit trust decision, extends the reach of a compromised upstream issuer.

## Self-Issued Grants {#security-self-issued-grants}

In a self-issued JWT assertion grant, the actor is the grant's issuer and asserts its own delegation.  No upstream AS vouches for the actor or the delegation, so the grant alone would let an attacker assert any (subject, actor) pair.  This profile therefore rejects such grants by default.

When self-issued grants are enabled, this profile requires an independent delegation basis, and it requires single use unless the enabling specification expressly permits repeated redemption of a sender-constrained grant ([JWT Assertion Grants](#jwt-assertion-grants)).  The enabling specification or policy defines the other controls, such as keys pinned for the self-issuing party.  The AS accepts such grants only within its own trust domain ([JWT Assertion Grants](#jwt-assertion-grants)).

## Confused Deputy and Authorization Bypass

An RS that evaluates only `sub` when `act` is present lets an actor exploit the subject's permissions without the subject's ongoing consent.  An RS that applies [Actor Authorization](#actor-authorization) on some request paths but not others, including introspection-based paths, lets an attacker bypass its actor policy.  Clients can also overinterpret `actor_profile_required: true` when the paths a deployment documents differ from those it enforces.

## Shared Client Registrations

When several actors share one client registration, a JWT client assertion and the `may_act` path name the shared client, so recipients cannot tell those actors apart.  An actor credential that names each actor, such as a JWT access token issued to each, gives each a distinct (`act.iss`, `act.sub`) pair.  Likewise, when a client that is not the actor redeems an unbound JWT assertion grant as its named redeemer ([Delegation in the Assertion](#grant-delegation)), a bearer token that it receives names the grant's actor as presenter, but that client holds it.

## Subject Namespace Translation {#subject-namespace-translation}

Trust to translate `sub` into another namespace is separate from trust to sign tokens.  A translated `sub` is authoritative only within the trust context of the issuer that translated it; equivalence to an upstream subject needs further evidence, such as a trust agreement or an identity-chaining mechanism.

## Presenter Rebind {#presenter-binding}

Without a binding to the presenter's key, anyone who obtains a token can replay it.  Rebind of a JWT access token needs no proof from the prior presenter, so a requester holding a leaked bound token can rebind it to an actor that it establishes and that is authorized for the subject.  The requester check on a JWT access token `subject_token` ([JWT Access Token](#jwt-access-token-as-subject-token)) limits this to requesters that local policy permits to exchange such tokens, but does not show that the prior presenter agreed to the handoff.

## Delegation Revocation {#delegation-revocation}

Revoking a token ({{RFC7009}}) does not revoke the delegation behind it or the tokens derived from it, which remain usable until they expire unless another mechanism revokes them.  Short token lifetimes and introspection at sensitive resources limit that window ([Delegation Check](#delegation-check)).  Long-lived refresh tokens can delay revalidation of an upstream delegation; how delegation state is stored and how revocation crosses hops are deployment matters.

# Privacy Considerations {#privacy}

A delegation chain can reveal user behavior, enterprise topology, software suppliers, and internal tool composition.  An issuer controls that disclosure through the audiences it issues delegated tokens to and the extension members it puts in actor objects that it creates.  Issuers SHOULD include in an actor object they create only the optional information that the token's recipients need.  Inherited actor objects are copied unchanged unless omission is permitted ([Omitting Prior Actors](#omit-prior-actors)), and introspection can filter inner actors for a particular recipient ([Token Introspection](#token-introspection)).

Pairwise subject identifiers reduce correlation across relying parties.  An identifier that is never reassigned prevents a later entity from inheriting an earlier entity's identity.

# IANA Considerations

## OAuth URI Registration {#iana-oauth-uri}

IANA is requested to register the following value in the "OAuth URI" registry:

*  URN: `urn:ietf:params:oauth:grant-profile:actor-profile`
*  Common Name: OAuth Actor Profile for Delegation
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document

## OAuth Authorization Server Metadata Registry

IANA is requested to register the following value in the "OAuth Authorization Server Metadata" registry ({{RFC8414}}):

*  Metadata Name: `actor_profile_token_exchange`
*  Metadata Description: JSON object advertising the Token Exchange inputs and outputs that the AS accepts in requests to which this profile can apply
*  Change Controller: IETF
*  Reference: [Authorization Server Metadata](#authorization-server-metadata) of this document

## OAuth Protected Resource Metadata Registry

IANA is requested to register the following value in the "OAuth Protected Resource Metadata" registry ({{RFC9728}}):

*  Metadata Name: `actor_profile_required`
*  Metadata Description: Boolean indicating that delegated access to the resource requires actor information conforming to this profile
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

Alice authorizes a travel assistant to book a trip.  The enterprise AS issues an ID-JAG naming the assistant as actor.  The assistant redeems it at the travel provider for an access token.  When the booking tool exchanges that token for an access token to the inventory service, the travel provider AS authenticates the tool, authorizes it to act for Alice, and adds it as the outermost actor.

The examples show only the members relevant to this profile and omit others, such as `exp` and `iat`.  Request parameters are shown one per line without URL encoding, and long lines are wrapped as {{RFC8792}} specifies.  AgentJKT and ToolJKT, as in [the Introduction's table](#illustrative-use-case), name the assistant's and the booking tool's keys; `cnf.jkt` carries their thumbprints.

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

The enterprise AS issues an ID-JAG that names the assistant as actor and is bound to AgentJKT:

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

`client_id` names the assistant's client registration at the travel provider, which ID-JAG requires.  `act.sub` is the `sub` of the assistant's client assertion (its `client_id` at the enterprise AS), and `act.iss` is the enterprise AS ([Actor Tokens](#actor-tokens)).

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

The access token's `aud` names the booking tool's API, an audience that the tool may use in a subject token ([JWT Access Token](#jwt-access-token-as-subject-token)).  The exchange is a presenter rebind ([Presenter Transitions](#token-exchange-presenter-model)).  The AS confirms that the tool may act for Alice, adds it as the outermost actor over the inbound chain, and binds the token to ToolJKT, which the tool's client authentication and DPoP proof establish as its key ([Presenter Binding](#delegated-pop-validation)).  This AS's policy treats an inventory check as part of creating a booking, so `inventory:check` stays within the access token's scope ceiling ([Token Exchange](#token-exchange-processing)):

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

`act.sub` is the tool's `client_id`, and `act.iss` is the AS at which it is registered ([Actor Tokens](#actor-tokens)).  The inventory service authorizes Alice and the booking tool; the assistant is prior-actor context, kept for audit ([Validating an Inbound Chain](#validate-inbound-chain)).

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

`act.sub` is the client assertion's `sub`, and `act.iss` is the AS at which the worker is registered ([Actor Tokens](#actor-tokens)).

The Reports API validates the token and the DPoP proof for WorkerJKT.  It then makes both checks of [Actor Authorization](#actor-authorization): the billing job holds `reports:generate`, and local policy lets the report worker exercise it for the billing job.  If that policy names only the billing job, a token in which the same worker acts for another job fails the actor check.  The Reports API rejects that token with `actor_unauthorized`, although the worker's own credentials are valid.

Local policy authorizes the report worker to run a long report job that can outlast the billing job's access token.  The AS therefore also returns a refresh token ({{Section 2.2.1 of RFC8693}}) and records the `act` chain for the grant ([Authorization Code and Refresh Token Grants](#delegated-token-issuance)).  The worker is a confidential client, so the refresh token is bound to that client, not to WorkerJKT ({{Section 5 of RFC9449}}).  To refresh, the worker authenticates with a new client assertion and presents a new DPoP proof for WorkerJKT:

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

Client authentication establishes that the requester is the recorded outermost actor, and the DPoP proof shows that it holds WorkerJKT, so the AS binds the refreshed token to that key ([Binding by Proposed Key](#output-binding-rules)).  The AS carries the recorded chain into the refreshed token; only token-specific claims, such as `jti`, change:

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

The AS might no longer be able to recover the recorded chain, for example because the grant still identifies a recorded chain but the chain record it references is confirmed lost.  In that case, the AS rejects the refresh rather than issue a token without `act`:

~~~
HTTP/1.1 400 Bad Request
Content-Type: application/json
Cache-Control: no-store

{
  "error": "invalid_grant"
}
~~~

# Acknowledgments
{:numbered="false"}

The author thanks the OAuth Working Group for the specifications on which this profile builds.

# Document History
{:numbered="false"}

[[ To be removed from the final specification ]]

-03

* Narrowed the base to actor representation, chain propagation, presenter binding, and resource server validation; Transaction Tokens, the TTS, and workload credentials move to a companion profile.
* Removed the `sub_profile` rules and `entity_profiles_supported`, and reduced `actor_profile_token_exchange` to three token-type arrays.
* Rewrote the processing as one issuance procedure for every grant, with each grant section defining only its inputs.
* Applied the profile only where it is required or elected, and only to inputs that have a validation profile.
* Rejected an actor that identifies the subject, and made client-based actor identifiers stable and unique across tenants.
* Bound tokens only to a key established as the actor's, and required binding when it is requested and established.
* Gave each subject token type its continuation, rebind, and scope-ceiling rules, with continuation before `may_act`.
* Added a redeemer check for unbound assertion grants and separated issuer authority from local actor policy.
* Required positive evidence of chain completeness, and treated a recorded refresh chain as grant state.
* Required the resource server's (subject, actor) check for every request accepted as delegated.
* Gave more rejections an error code and a precedence.
* Widened the companion extension points, and allowed copying an unrecognized claim into an issued token only under a defined propagation rule.

-02

* Added Omitting Prior Actors: chains stay complete by default, and a profile or trust agreement can permit omitting inner actors, never the outermost actor or `act`.
* Consolidated processing: one table for the issued `act`, one presenter-transition table, Common Issuance Rules, one resource server procedure, and a four-step Token Exchange procedure.
* Cited ID-JAG -06 and, as a normative reference, the JWT-DPoP grant draft for `jwt-dpop` redemption and its errors.
* Rejected rebind of a DPoP- or mTLS-bound assertion grant and refresh tokens issued by another AS.
* Every rebind confirms the actor's authorization; one that names the current outermost actor keeps the chain unchanged.
* Made `sub_profile` optional, with policy rejection limited to the subject and outermost actor.
* Strengthened the TTS scope rule and the ban on inferring delegation from the requesting client.
* Added requester checks on JWT access token and Transaction Token `subject_token`s, `may_act` rejection when the client must become the actor, and rules binding a directly redeemed unbound grant's output only to the outermost actor's key, with no bearer fallback when binding is requested or required.
* Defined when profile conformance is required, and stated resource server actor authorization as one conditional requirement.
* Prevented bearer fallback when the recipient cannot validate the token's confirmation method, required introspection responses to carry a sender-constrained token's `cnf`, and allowed a bearer output on bound continuation only where local policy and the rules for that exchange permit it.
* Required `act` on an authorization code token issued under an independent delegation basis, and pointed `act` extension member naming to the JWT claim-name rules.
* Required an accepted `aud` on a JWT access token `actor_token`, the registering AS as `act.iss` on the `may_act` path, Identifier Reconciliation of a TTS's `req_wl` with the new actor, and top-level `cnf` for a sender-constrained Transaction Token; classified self-issued grants from trusted issuer and namespace information; applied the matching row's delegation check on direct redemption; and allowed the bearer-to-bound upgrade on any presenter rebind.
* Pinned error precedence and `invalid_target` for an unmet `actor_profile_required`; a grant's (`iss`, `jti`) is consumed only when a token is issued.
* Added companion-profile extension points for token types and sources of a new actor.
* Removed migration and token-lifetime guidance, made other operational and most privacy guidance descriptive, moved the full examples to the repository, and added concise cross-domain and service-to-service examples; the Introduction opens with the travel-booking token table.

-01

* Restructured and tightened the text: each rule has one home, dependencies are cited rather than restated, tables cover claim roles, token types, and error mappings, Token Exchange inputs share one processing algorithm, and Security Considerations point to the rules they rely on.  Removed the Conformance section, which restated those rules.
* Revised the Introduction to state what Token Exchange leaves open and the ID-JAG extension point this profile fills.
* Added hop and visible-hop terminology; only an introspection server filters the visible `act` chain.
* Required `client_id` in JWT access tokens, per {{RFC9068}}, and limited the JWT access token structure to JWT access token output.
* Reworked presenter transitions: bearer continuation by the authenticated outermost actor, rebind by a direct presenter credential or the `may_act` client, rejection of delegated requests that fit neither mode, a new Token Exchange actor only from an `actor_token` or the `may_act` path, issuance without `act` for requests that are not delegated, a refresh token's recorded `act` chain kept on Token Exchange and on the `refresh_token` grant, every requested audience and resource issued or `invalid_target` returned, and new-presenter proof only for sender-constrained output.
* Kept nested `act` informational for access control, per {{Section 4.1 of RFC8693}}: inner actors are prior-actor context only.
* Rebind now supersedes a sender-constrained assertion grant's binding and makes the grant single-use; grant replay protection depends on an enforced grant-level sender constraint and the (`iss`, `jti`) pair.
* Aligned error codes with {{Section 2.2.2 of RFC8693}} and {{Section 3.1 of RFC7523}}: `invalid_request` on Token Exchange, `invalid_grant` on JWT bearer grants, and `actor_unauthorized` for actor-policy denials, with explicit error precedence.
* Set an ID-JAG's `aud` to the Resource Authorization Server's issuer identifier, capped the scope issued from an assertion-grant or Transaction Token `subject_token`, required `jti` in assertion grants, and required an ID Token's `aud` to match the authenticated client.
* Aligned Transaction Token rules with the Transaction Tokens draft: `act` only for delegation, `sub` unchanged on replacement, scope within the `subject_token`'s authority, and presenter proof and rejection per the deployment profile.
* Used `may_act.iss` as the identifier context when present, and preserved inherited actor objects, their extension and confirmation members, and unrecognized `sub_profile` values unchanged.
* Resource servers validate mTLS-bound tokens, require `iss` on every visible actor object when conformance is required, identify the outermost actor by its (`act.iss`, `act.sub`) pair, treat a missing `act` in introspection as an error only when delegation is indicated, and enforce the depth limit.
* Clarified actor-token classification and validation for standalone JWT client assertions, JWT access tokens, and WIMSE workload credentials, including each type's `act.iss` and a client check for a bearer JWT access token.
* Tightened the metadata triggers and added the ID-JAG token type to `requested_token_types_supported`.
* Removed BCP 14 keywords from guidance no other party can observe, made RFC 6749, RFC 7800, OpenID Connect Core, and ID-JAG normative, corrected citations, and aligned the examples on one travel scenario.

-00

* Initial version.
