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
  RFC8707:
  RFC9449:
  I-D.ietf-oauth-transaction-tokens:
  I-D.ietf-wimse-identifier:
  I-D.ietf-wimse-workload-creds:
  I-D.ietf-wimse-wpt:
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

informative:
  RFC8725:
  RFC8792:
  I-D.ietf-oauth-identity-chaining:
  OpenID.Federation:
    title: "OpenID Federation 1.0"
    author:
      org: OpenID Foundation
    date: 2024-05-01
    target: https://openid.net/specs/openid-federation-1_0.html

...

--- abstract

This document defines a common representation of delegated actors in OAuth JSON Web Token (JWT) assertion grants, JWT access tokens, and Transaction Tokens.  It profiles the `act` claim defined by OAuth 2.0 Token Exchange, requires issuer-scoped actor identifiers, and can carry the `sub_profile` claim to classify actor entity types.  It specifies token processing, delegation-chain propagation, sender-constraint handling, and discovery metadata, so that issuers and resource servers in different trust domains interpret delegated actors consistently.

--- middle

# Introduction

Delegated requests can pass through several services and trust domains.  Each recipient needs to distinguish the subject whose authorization is exercised, the actor exercising it, and the OAuth client requesting the token: `sub` identifies the authorizing principal, `act.sub` the actor, and `client_id` the client registration.  This profile makes the actor explicit in the token rather than leaving it to be inferred from client registration, without redefining client identity or subject semantics.

Alice authorizes an AI travel assistant to book a trip.  The enterprise AS issues an Identity Assertion JWT Authorization Grant (ID-JAG) naming the assistant as actor, the assistant redeems it at the travel provider for an access token, and the provider's booking tool exchanges that token for a Transaction Token.  Each trust domain issues a new token under its own policy, and the outermost actor changes only when a new presenter is established:

| Token | Subject | Outermost actor | Prior actor | Presenter key |
|-------|---------|-----------------|-------------|---------------|
| ID Token | Alice | | | |
| ID-JAG | Alice | Assistant | | AgentJKT |
| Access token | Alice | Assistant | | AgentJKT |
| Transaction Token | Alice | Booking tool | Assistant | ToolJKT |
{: #illustrative-use-case title="Tokens in the Travel-Booking Flow"}

Each actor object identifies its actor by `sub` within the namespace that its `iss` identifies.  In the Transaction Token, the booking tool is the outermost actor, and the assistant is nested beneath it as the prior actor:

~~~json
{
  "sub": "https://idp.enterprise.example/users/alice",
  "act": {
    "sub": "https://tools.travel-provider.example/booking-tool",
    "iss": "https://tools.travel-provider.example",
    "act": {
      "sub": "https://agents.enterprise.example/travel-assistant",
      "iss": "https://as.enterprise.example"
    }
  }
}
~~~
{: #travel-act-chain title="Delegation Chain in the Transaction Token"}

[Cross-Domain Delegation Example](#appendix-cross-domain) gives the requests and tokens for this flow, and [Service-to-Service Delegation Example](#appendix-service-to-service) gives a shorter flow that ends in a resource server's authorization decision.

OAuth 2.0 Token Exchange {{RFC8693}} defines the `act` claim for the current actor and prior actors, but leaves "the specifics of representing a composite token" to implementations ({{Section 1.1 of RFC8693}}).  It notes that the `iss` and `sub` claims together "might be necessary" to identify an actor ({{Section 4.1 of RFC8693}}), but it does not require an identifier context or classify actors.  Its delegation example derives the `act` claim from the subject of the `actor_token` ({{RFC8693, Appendix A.2.5}}), but it does not specify actor validation and derivation rules for each token type, how `act` propagates across JWT assertion grants, JWT access tokens, and Transaction Tokens, or how the actor relates to a sender-constrained presenter.  Without a common profile, deployments face five interoperability gaps:

*  **No issuer-scoped actor identity.** Without an identifier context for `act.sub`, a recipient cannot tell which namespace an actor identifier belongs to.
*  **Inconsistent actor representation across token types.** Actor context has no representation that survives transformation among JWT assertion grants, JWT access tokens, and Transaction Tokens, or that ties the outermost actor to the sender-constrained presenter's key.
*  **Implicit delegation via client identity.** A client registration alone might not identify the actor, particularly when one registration serves several agents or workloads, when requests pass through intermediaries, or when tokens cross trust domains.
*  **No discovery for actor-profile support.** Neither AS metadata {{RFC8414}} nor Protected Resource Metadata {{RFC9728}} defines parameters for advertising actor-profile support.
*  **No actor classification rules.** {{I-D.mora-oauth-entity-profiles}} defines entity profile values for `sub` and within `act`, but leaves to a separate specification the rules for assigning an actor's classification and carrying it along a delegation chain.

This document profiles `act` to close those gaps.  It defines:

*  Issuer-scoped actor identifiers and entity classification using `sub_profile`.
*  Rules for validating, extending, and preserving actor information when tokens are exchanged or reissued.
*  Presenter continuation and rebind rules for sender-constrained tokens, including upgrades from bearer tokens.
*  Resource server authorization of the subject and the outermost actor, identified by (`act.iss`, `act.sub`), and metadata for advertising profile support.
*  Extension points for companion profiles that provide additional delegation evidence.

This profile applies to human, service, workload, and AI agent delegation.  The requirements of the underlying specifications, including {{RFC8693}}, {{RFC9068}}, {{RFC9449}}, and {{I-D.ietf-oauth-transaction-tokens}}, continue to apply unless this document states otherwise.  [Profile Scope](#profile-scope) describes the supported token paths and the boundary between representation and authorization policy.

## Relationship to Related Work

*  **OAuth Token Exchange ({{RFC8693}})** defines the `act` claim and exchange mechanism profiled here.
*  **Identity Chaining ({{I-D.ietf-oauth-identity-chaining}})** propagates subject identity across domains and can be combined with this profile's actor representation.
*  **Identity Assertion JWT Authorization Grant (ID-JAG, {{I-D.ietf-oauth-identity-assertion-authz-grant}})** defines the issuance and consumption of JWT authorization grants.  It permits `actor_token` inputs but leaves their processing, and whether the issued grant carries the `act` claim, to future profiles or extensions; this document is one such profile, through its Token Exchange and JWT assertion-grant rules.
*  **OAuth Entity Profiles ({{I-D.mora-oauth-entity-profiles}})** defines the classification claims, metadata, and registry used by this profile.
*  **Transaction Tokens ({{I-D.ietf-oauth-transaction-tokens}})** defines the token and service model extended here with actor claims and processing rules.
*  **WIMSE Workload Identity ({{I-D.ietf-wimse-workload-creds}}, {{I-D.ietf-wimse-wpt}})** defines workload credentials and proofs used in [the cross-domain example](#appendix-cross-domain).  This profile also supports other presenter-authentication mechanisms.

# Conventions and Definitions {#conventions}

{::boilerplate bcp14-tagged}

This document uses the OAuth terminology defined in {{RFC6749}} and {{RFC8693}}, and the terms Transaction Token, Transaction Token Service (TTS), and Trust Domain defined in {{I-D.ietf-oauth-transaction-tokens}}.  AS and RS denote authorization server and resource server, respectively.

This document uses the following terms:

Actor:
: A party that acts for the subject.  A delegated token identifies the current actor, which makes the request and is called the outermost actor, in its top-level `act` object, and any prior actors in the `act` objects nested within it.

Subject:
: The principal whose authorization is exercised, identified by the token's `sub` claim.

Delegated-Access Requirement:
: A resource policy that permits a request on a particular path or for a particular operation only when the RS establishes that a distinct actor is authorized to act for the subject.

Presenter:
: The party that a token identifies as its current holder: for a delegated token, the outermost actor.  The party requesting a Token Exchange can differ from the presenter of its `subject_token`.  In presenter continuation, bound or bearer, no source of a new actor establishes the presenter, so the issued token keeps the `subject_token`'s presenter; in presenter rebind, a source of a new actor ([Delegation Chains](#delegation-chains)) establishes the issued token's presenter, even one that matches the inbound outermost actor ([Determine the Presenter and Binding](#token-exchange-presenter-model)).

Grant Profile:
: A specification that defines how a JWT authorization grant is issued and redeemed, such as ID-JAG {{I-D.ietf-oauth-identity-assertion-authz-grant}}.

Deployment Profile:
: Rules that a deployment defines outside this document, such as a Transaction Token's confirmation method, presenter proof, and rejection procedure ([Transaction Token Claims](#transaction-tokens)), or a proof mechanism that it uses at a token endpoint.

Omission Marking:
: An indication, defined by the profile or trust agreement that permits omission, that an issuer omitted inner actor objects; an issuer puts it in the token, and it is carried into introspection responses and recorded refresh-token state ([Omitting Prior Actors](#omit-prior-actors)).

Examples are illustrative and can omit claims, parameters, or validation steps unrelated to this profile.

This document names nested claims by dot path: `act.sub` is the `sub` member of the `act` object, and `act.act.sub` is the `sub` member of the `act` object nested within it (the prior actor in a depth-2 chain).

# Actor Profile for Delegation {#actor-profile}

## Applicability {#applicability}

When an implementation uses this profile to represent an actor distinct from the subject, it MUST apply the applicable requirements of [Actor Profile for Delegation](#actor-profile).

Profile conformance is required for a token or assertion on a path that the applicable grant profile or local policy designates as requiring it, and for a delegated token for a resource that requires it, as the resource's `actor_profile_required` metadata or configuration indicates ([Protected Resource Metadata](#protected-resource-metadata)); for an opaque access token, a documented introspection path that provides equivalent actor information meets that requirement ([Token Introspection](#token-introspection)).  Advertising support for this profile in AS metadata does not by itself require conformance for a particular exchange.  At a resource that requires conformance, a request without a delegated-access requirement can still use a token without `act` ([Validating Delegated Requests](#validating-delegated-requests)).

## Profile Invariants {#profile-invariants}

| Claim | Meaning |
|-------|---------|
| Top-level `sub` | Subject whose authorization is exercised |
| Outermost (`act.iss`, `act.sub`) | Canonical identifier of the current actor |
| Inner `act` objects | Prior actors, ordered from most recent to earliest |
| `client_id`, `azp` | OAuth client identity |
| Top-level `cnf` | Current presenter's key or certificate binding |
{: title="Meaning of Profile Claims"}

Inner actors have the trust properties described in [Validate the Inbound Chain](#validate-inbound-chain).

A profile-conforming outermost actor identifies the subject if its (`act.iss`, `act.sub`) equals the token's (`iss`, `sub`), or if [Identifier Reconciliation](#identifier-reconciliation) establishes, using any validated tenant context, that the two identify the same entity. In either case, consumers MUST NOT infer a delegation relationship.

## Profile Scope {#profile-scope}

Delegation approval, trust frameworks, identifier mappings, and acceptance of incomplete chains depend on deployment policy. Cross-domain deployments require agreements on permitted delegation relationships and namespaces.  Whether delegation crosses trust domains depends on issuer context, actor identifiers, and those agreements; the top-level `iss` claim alone does not always show it.

This document defines issuance of the JWT output types listed below.  [Token Introspection](#token-introspection) optionally supports equivalent claims for delegated opaque access tokens. Opaque access tokens as Token Exchange inputs are outside the interoperable scope of this document.

### Supported Token Types

| Role | Supported credentials |
|------|-----------------------|
| Token Exchange `subject_token` | JWT assertion grant, JWT access token, ID Token, refresh token, Transaction Token |
| Token Exchange `actor_token` | Workload identity credential, JWT client assertion, non-delegated JWT access token |
| TTS `subject_token` | JWT assertion grant, JWT access token, Transaction Token |
| Issued token | JWT assertion grant, JWT access token, Transaction Token |
{: title="Supported Credentials by Role"}

An implementation can issue any token type in the Issued token row from any supported input, as endpoint policy and the grant type allow, and need not support every combination.  The issued token's own rules govern its actor information: [JWT Assertion Grant Output](#jwt-assertion-grant-issuance), [JWT Access Token Output](#jwt-access-token-propagation), [TTS Request Processing](#transaction-token-output-rules), or, for a token type that a companion profile defines, that profile ([Companion Profiles and Extension Points](#companion-profile-extensibility)).

## Actor Object Structure {#actor-object-structure}

An actor object conforming to this profile is a JSON object, the value of an `act` claim, with the members defined below.

~~~
act-object = {
  "sub"           : StringOrURI,        ; REQUIRED
  "iss"           : StringOrURI,        ; REQUIRED
  ? "sub_profile" : JSON String,        ; OPTIONAL
  ? "act"         : act-object,         ; OPTIONAL
  * StringOrURI => any                  ; other extension claims
}
~~~

`sub`:
: REQUIRED.  The subject identifier of the actor ({{Section 4.1 of RFC8693}}), a StringOrURI {{RFC7519}}.

`iss`:
: REQUIRED.  For any actor identifier scheme, `act.iss` MUST identify the issuer or namespace context used when assigning or asserting `act.sub`.  Together, (`act.iss`, `act.sub`) form the canonical actor identifier.

  Implementations MUST NOT interpret `act.iss` as the current token issuer, credential issuer, or hop-provenance marker.  These entities can coincide but have distinct roles.  HTTPS URLs and workload-identity URNs are examples of possible context identifiers.

  For example, a TTS at `https://tts.travel-provider.example` can issue a Transaction Token whose booking-tool actor has `act.iss` set to `https://tools.travel-provider.example`, the Workload Identifier Origin of the tool's workload identifier, although `https://as.travel-provider.example` issued the tool's workload credential.  The TTS signs the token, the AS issues the credential, and that origin supplies the namespace for the tool's identifier.

`sub_profile`:
: OPTIONAL.  A space-delimited list of entity profile values classifying the actor identified by `act.sub`, such as `"service ai_agent"`.  {{I-D.mora-oauth-entity-profiles}} defines its syntax, its values, and their registry.  An implementation that does not process actor classification handles `act.sub_profile` like any other unrecognized actor member.  An issuer takes a new outermost actor's `act.sub_profile` from a classification that the actor's validated credential, its client registration, or local policy for its (`act.iss`, `act.sub`) pair establishes.

  A recipient MUST NOT assume an entity type for an actor whose `sub_profile` is absent or unrecognized.  A resource that requires a particular actor type MUST NOT grant access on an absent or unrecognized value; it needs a classification from an issuer it trusts to assert it.

  A top-level `sub_profile` claim ({{Section 4.2 of I-D.mora-oauth-entity-profiles}}) classifies only the token's `sub`; it does not affect `sub_profile` values within `act` objects.

`act`:
: OPTIONAL.  The actor object of the next prior actor in the [delegation chain](#delegation-chains).  An actor object conforms to this profile only when every actor object nested within it also conforms.

Issuers and consumers MUST ignore unrecognized `act` members unless another specification or local policy defines their meaning.  An issuer that preserves a validated delegation chain copies them in inherited `act` objects unchanged, as [Determine the Output Chain](#determine-output-chain) requires.  Extension members identify or describe the actor ({{Section 4.1 of RFC8693}}), and their names follow the claim-name rules in {{Section 4 of RFC7519}}.

An `act` object that omits the `iss` claim conforms to {{RFC8693}} but does not conform to this profile.  For such an object:

*  Implementations MUST NOT infer semantics for absent claims.
*  When profile conformance is required for the token or assertion ([Applicability](#applicability)), or the recipient is an issuer that has elected to issue a profile-conforming output ([Delegation Chains](#delegation-chains)), the recipient MUST reject the token or assertion.
*  Otherwise, an AS MAY apply local rules for non-profile processing.  It MUST NOT carry the nonconforming chain into a profile-conforming output, including by adding `iss` to an inherited actor, and it MUST reject a request requiring a profile-conforming output as an input-validation failure ([Error Responses](#actor-profile-error-responses)).

## Identifier Reconciliation {#identifier-reconciliation}

Identifiers from different claims or namespaces identify the same entity only when configured mapping rules establish it; string similarity or shared naming patterns do not.  If no applicable mapping exists or reconciliation fails, an implementation MUST treat the identifiers as distinct and MUST reject a request or token whose processing requires them to identify the same entity.

## Delegation Chains {#delegation-chains}

Delegation chains MUST use nested `act` objects as specified in {{Section 4.1 of RFC8693}}.  The outermost object identifies the current actor; in a complete chain, the innermost object identifies the first actor authorized by the subject.  This profile defines one linear chain per token; concurrent delegations use separate tokens.

A **hop** is one `act` object in a delegation chain; a chain's delegation depth is its number of hops.  The **inbound chain** is the complete `act` structure that an inbound token carries, of any depth.

[Delegation Chain in the Transaction Token](#travel-act-chain) shows a chain of depth 2: Alice (`sub`) authorized the travel assistant (inner `act`), and the booking tool (outermost `act`) is the current presenter.  The TTS established that the booking tool may act for Alice and that the input token named the assistant as its current actor; the chain does not show that the assistant agreed to the handoff ([Presenter Binding](#presenter-binding)).

A token represents delegation when a distinct actor is authorized to act for the subject. Such a token MUST carry a conforming [actor object](#actor-object-structure). Otherwise the issuer MUST omit `act`. An issuer MUST NOT establish delegation, or make the OAuth client the actor, solely because `sub` differs from `client_id` or no explicit actor credential is present, and a recipient MUST NOT infer delegation from `client_id`, `azp`, or other client identity alone.  The `act` claim represents explicit delegation, even when the issuer derives the actor from authenticated client context, as on the [`may_act`](#may-act) path.

In Token Exchange, the AS establishes a new actor or carries an inbound chain under [Determine the Presenter and Binding](#token-exchange-presenter-model) and [Determine the Output Chain](#determine-output-chain).  Only the following sources establish a new actor:

*  a validated direct [actor credential](#actor-tokens) presented as `actor_token`, which names the actor in its top-level `sub`;
*  the authenticated client, on the [`may_act`](#may-act) path at an AS other than a TTS; and
*  a source that a companion profile defines ([Companion Profiles and Extension Points](#companion-profile-extensibility)).

A grant, consent record, `may_act` claim, or policy rule that authorizes delegation is an independent delegation basis.  In Token Exchange, such a basis can authorize an actor only after the actor's identity has been established.  A Token Exchange that establishes no new actor and has no inbound `act` chain does not represent delegation.  Outside Token Exchange, an actor that an independent delegation basis identifies under [Other Grants and Refresh Tokens](#delegated-token-issuance), or that a source defined by a companion profile establishes, is a new actor in [Determine the Output Chain](#determine-output-chain).  This does not apply on a grant whose rules carry an existing chain forward instead: direct redemption of a JWT assertion grant that carries `act` ([JWT Assertion Grants](#jwt-assertion-grants)), the `refresh_token` grant, or a grant type whose companion profile says that its redemption carries the chain forward.

An AS or TTS MUST apply [Validate the Inbound Chain](#validate-inbound-chain) and then [Determine the Output Chain](#determine-output-chain) when [Applicability](#applicability) requires actor-profile conformance or the issuer elects to issue a profile-conforming output.  The issuer makes that election from its configuration before it validates the request, for example for a grant profile, an endpoint, or a resource that requires conformance; the shape of an inbound or issued `act`, which {{Section 4.1 of RFC8693}} also permits to carry `iss`, does not make it, and neither does advertising support for this profile in AS metadata.  The invoking grant, Token Exchange, or TTS rules supply token-specific preconditions and delegation-authorization requirements.  Nonconforming actor objects, including those missing `iss`, MUST NOT enter these steps; [Actor Object Structure](#actor-object-structure) defines the handling of an object missing `iss`.  On a request to which this profile applies, an `act` claim in a `subject_token` or authorization grant MUST NOT enter these steps unless the issuer implements a credential validation profile, in this document or in a companion profile, that applies to that input; recognizing the input's token-type URI alone does not show that one applies.  If none applies, the issuer MUST reject the request as an input-validation failure ([Error Responses](#actor-profile-error-responses)).  When this profile does not apply, the issuer processes the request under the applicable grant and token specifications, including when an input carries `act`.  The steps say "the AS"; they apply equally to a TTS.

### Validate the Inbound Chain {#validate-inbound-chain}

The AS MUST validate the token carrying the inbound chain (the *carrier token*) per the type-specific rules applicable to that token before extracting actor claims.  When the AS uses a chain recorded for a refresh token's grant, which it issued, on the `refresh_token` grant or for a refresh token `subject_token`, validation of the refresh token takes the place of carrier-token validation, the steps below, and the depth limits on that chain as recorded; [Other Grants and Refresh Tokens](#delegated-token-issuance) gives the checks that the AS can repeat.  For the outermost `act` object, the AS MUST:

1.  Verify that `act.sub` is present.  If it is absent, reject the input under [Error Responses](#actor-profile-error-responses).
2.  Verify that local policy trusts the token issuer to assert (`act.iss`, `act.sub`); otherwise, reject the input under [Error Responses](#actor-profile-error-responses).  [Deployment Considerations](#deployment-considerations) lists mechanisms for this deployment-specific trust decision.
3.  Reject the input as an input-validation failure if the outermost actor identifies the subject under [Profile Invariants](#profile-invariants).

Implementations MUST set and enforce a local maximum on the number of visible `act` objects.  A hop is **visible** to a recipient when it appears in the token's `act` chain as received, after any omission under [Omitting Prior Actors](#omit-prior-actors) or filtering by an introspection server.  Depth 1 is the interoperable minimum.  On a path configured to extend an inherited chain, an issuer MUST NOT reject an otherwise permitted extension from visible depth 1 to visible depth 2 solely because of its visible-depth limit.  On a path configured to accept nested chains, a recipient MUST NOT reject an otherwise valid chain of visible depth 2 solely because of that limit.  Cross-domain multi-hop implementations SHOULD support depth 4 or greater; local policy can still deny a particular delegation.  Recipients MUST reject an over-limit inbound token as invalid under the applicable token-processing rules.  An implementation that also limits total depth MUST reject a chain unless it establishes either that the chain is complete ([Omitting Prior Actors](#omit-prior-actors)) and within its limit, or, from trusted evidence, that the total, including every hidden actor, is within its limit; a limit on visible depth counts only the actors received.

Interoperable processing under this profile is defined around `sub` and the outermost actor.  Inner actors are **prior-actor context**: kept for audit and downstream use, and, as {{Section 4.1 of RFC8693}} specifies, informational only.  No AS, TTS, or RS uses them in an access-control decision, including scope determination.  Structural rules, such as the depth limit, the actor object requirements, and a local limit on repeated identifiers ([Determine the Output Chain](#determine-output-chain)), still apply to every actor object.  A revocation check for a prior delegation uses the sources that [Delegation Revocation](#delegation-revocation) permits, not nested `act` objects.

An inner `act` object is endorsed only by the carrier token's signature, not by independent verification at each prior hop.  For inner `act` objects, the AS MAY rely on trust in the carrier token's issuer, established by validating the carrier token, instead of independently validating each hop.  The AS MUST NOT treat preserved prior-actor context as independently authenticated.

[Validate Delegation When an Actor Is Present](#grant-delegation) adds requirements for JWT assertion grants.

### Determine the Output Chain {#determine-output-chain}

The AS MUST apply the first row that matches the request:

| Request | Delegation check | Issued `act` |
|---------|------------------|--------------|
| Establishes a new actor whose (`act.iss`, `act.sub`) exactly matches the inbound outermost actor's | MUST confirm that the actor is authorized to act for `sub` | The inbound chain, unchanged |
| Establishes any other new actor | MUST confirm that the actor is authorized to act for `sub` | A new outermost [actor object](#actor-object-structure), with any validated inbound chain nested beneath it |
| Establishes no new actor and carries a validated inbound chain | SHOULD evaluate the preserved relationship | The inbound chain, unchanged |
| Establishes no new actor and carries no chain | None | No `act` claim |
{: #output-chain-rules title="Issued Actor Chain by Request"}

If the new actor's pair matches the inbound outermost actor's only through a local mapping, the second row applies.  Local policy can limit repeated identifiers deeper in the chain as a structural check ([Validate the Inbound Chain](#validate-inbound-chain)).  The AS confirms or evaluates the relationship under local policy, for example through a grant, consent record, or policy rule.  If the relationship is prohibited, or a required relationship cannot be confirmed, the AS MUST reject the request with the `actor_unauthorized` error code, except that when it rejects a `refresh_token` grant request because a delegation on which the recorded grant depends has been revoked ([Delegation Revocation](#delegation-revocation)), it uses `invalid_grant` ([Error Responses](#actor-profile-error-responses)).  The request establishes no distinct actor when the new actor's (`act.iss`, `act.sub`) equals the (`iss`, `sub`) of the input that establishes the subject and both are in a namespace in which that pair is unique, or when [Identifier Reconciliation](#identifier-reconciliation) establishes, using any validated tenant context, that the actor and the subject identify the same entity.  The AS MUST reject such a request as an input-validation failure ([Error Responses](#actor-profile-error-responses)) rather than issue a token with or without `act`.  Conversely, when an issuer adds a new outermost actor object (the second row), it MUST NOT give it an (`act.iss`, `act.sub`) equal to the issued token's (`iss`, `sub`) when the two identify different entities, because recipients then do not infer delegation ([Profile Invariants](#profile-invariants)); it uses a tenant-specific `act.iss` ([Validate the Actor Token](#actor-tokens)) or rejects the request with `actor_unauthorized`.  An inherited or recorded actor is carried unchanged, as the table above and [Other Grants and Refresh Tokens](#delegated-token-issuance) require, with their error codes.  If such an actor is the outermost actor and would identify the issued token's subject under [Profile Invariants](#profile-invariants), for example because the issuer translates `sub` or issues under a different `iss` than the input's, the AS cannot produce the required chain.

In the first three rows, the AS MUST preserve every inherited actor object and member unchanged, adding, removing, or rewriting no member, except as [Omitting Prior Actors](#omit-prior-actors) permits. If it cannot produce the required chain, it MUST reject the request under [Error Responses](#actor-profile-error-responses).

If adding the new outermost actor would exceed the depth limit ([Validate the Inbound Chain](#validate-inbound-chain)), the AS MUST reject with `invalid_request` rather than truncate the chain ([Error Responses](#actor-profile-error-responses)).  When adding a new outermost actor, an AS that also limits total depth MUST likewise reject with `invalid_request` unless it establishes, as that section requires for an inbound chain, that the issued chain's total, including every hidden actor, is within its limit.

### Omitting Prior Actors {#omit-prior-actors}

By default, an issuer that preserves or extends a delegation chain includes all of it or rejects the request.  The following rules govern omission:

*  **When omission is allowed**: An issuer MAY omit inner actor objects only when a profile or a trust agreement permits it and binds every party that relies on the issuer's chains, including recipients of derived tokens, to recognize the omission and carry its marking forward; a party that implements only this document cannot recognize the marking.
*  **How an issuer omits actors**: An issuer that omits actors MUST first apply [Validate the Inbound Chain](#validate-inbound-chain) and [Determine the Output Chain](#determine-output-chain), including their depth checks.  It MUST omit only whole inner actor objects, keeping the remaining ones in order with their members other than the nested `act` unchanged, and MUST NOT omit the outermost actor object or the `act` claim.
*  **How the omission is marked**: An issuer that omits actors MUST mark the omission in the issued token as the permitting profile or trust agreement defines.  That profile or trust agreement also defines how introspection responses report the omission and how recipients process an incomplete chain.
*  **Incomplete inbound chains**: An issuer that preserves, extends, or refreshes a chain it knows to be incomplete MUST reject the request unless omission is permitted as the first item describes.
*  **Establishing completeness**: The default above does not by itself establish that a chain is complete, because an issuer that preserves every actor it receives can still have received an incomplete chain; neither a chain's shape nor the absence of an omission marking shows completeness.  A recipient whose policy requires a complete chain MUST reject a chain unless it establishes completeness from a trusted positive assertion, such as `chain_complete: true` in an introspection response ([Token Introspection](#token-introspection)) or an assertion that an applicable profile or trust agreement defines, or from such a profile or agreement whose guarantee covers the chain as delivered to that recipient, including any introspection filtering.  Such a recipient MUST reject a chain that an omission marking it recognizes, or a `chain_complete` value of `false`, shows to be incomplete.
*  **TTS and refresh tokens**: A TTS and an AS processing the `refresh_token` grant MUST NOT omit actors, and each MUST carry forward any omission marking it recognizes ([TTS Request Processing](#transaction-token-output-rules), [Other Grants and Refresh Tokens](#delegated-token-issuance)).  Token Exchange with a refresh token as `subject_token` follows this section like any other Token Exchange.

[[ Open question for the working group: should a profile or trust agreement be able to let an issuer omit actors without a marking that recipients can detect?  As defined here, an issuer marks any omission, and an introspection response that omits or filters actors returns `chain_complete: false`. ]]

## Sender Constraint and Proof-of-Possession Validation {#delegated-pop-validation}

Per-actor confirmation members and prior-hop key provenance are outside the scope of this document; see [Companion Profiles and Extension Points](#companion-profile-extensibility).

The top-level `cnf` claim ({{RFC7800}}), when present, identifies the key or certificate of the current presenter.  When delegation is present, that current presenter is the party identified by the outermost `act` claim: when DPoP ({{RFC9449}}) is used, the top-level `cnf.jkt` MUST identify that party's key; when mTLS ({{RFC8705}}) is used, the top-level `cnf.x5t#S256` MUST identify that party's certificate.  The AS or RS MUST validate proof of possession against the top-level `cnf`, except that presenter rebind supersedes the binding of a Token Exchange `subject_token` whose type lets rebind supersede it ([Determine the Presenter and Binding](#token-exchange-presenter-model)); [Validating Delegated Requests](#validating-delegated-requests) gives the RS checks for each token type.  A recipient MUST NOT treat a token carrying a top-level `cnf` claim as a bearer token solely because it does not support the confirmation method.

An issuer MUST NOT bind a delegated token to a key or certificate that it has not established as the outermost actor's.  This rule governs the top-level `cnf` of a delegated token, not the binding of a refresh token to the client that holds it ({{Section 5 of RFC9449}}).  A proof of possession shows only that the requester holds a key, not whose key it is.  The issuer establishes that the key or certificate is the actor's only from one of the following:

*  a validated input or grant that already binds that key or certificate to that actor, as on bound continuation, including a refresh token bound to a key or certificate that the issuer established as that actor's when it issued the refresh token;
*  a confirmation key or certificate in the actor's validated credential;
*  authentication of a client that is that actor under [Identifier Reconciliation](#identifier-reconciliation), for a key or certificate that the authenticated client proves possession of in the same request;
*  on the authorization code grant, trusted authorization state, such as a consent record or the client's registration, that identifies the client as the actor for the grant, together with a code bound to the client's key ({{Section 10 of RFC9449}}, including through a pushed authorization request as {{Section 10.1 of RFC9449}} describes) and a redemption proof that matches that key; or
*  a method that a companion profile defines ([Companion Profiles and Extension Points](#companion-profile-extensibility)).

A request asks for a sender-constrained delegated token, and proposes its output key or certificate, by carrying a DPoP proof ({{RFC9449}}) or a proof under a mechanism that a deployment or companion profile defines for the output, or, when no proof in the request selects an output binding, because the client is registered for certificate-bound access tokens ({{RFC8705}}).  Registration for DPoP-bound ({{Section 5.2 of RFC9449}}) or certificate-bound ({{Section 3.4 of RFC8705}}) access tokens asks for, but does not by itself require, sender-constrained output.  A DPoP proof whose key matches only the binding of the `subject_token` or grant asks for one only where the rules for that grant or exchange say so; on a Token Exchange presenter rebind, it does not.  On bound continuation, the request proposes the `subject_token`'s binding, whatever other proof it carries.

If the issuer cannot establish that the proposed output key or certificate belongs to the outermost actor, it MUST reject the request when the applicable grant, profile, or policy requires sender-constrained output, whatever the source of the actor; [Error Responses](#actor-profile-error-responses) gives the error code.  If it cannot establish that and no such requirement applies, it MAY issue a bearer access token if the request satisfies all other issuance requirements.  For an output that is not an access token, whose `token_type` is `N_A` ({{Section 2.2.1 of RFC8693}}), when the request proposes an output key or certificate that the issuer cannot establish as the outermost actor's, the issuer MUST reject the request unless sender-constrained output is not required and the output's specification, or for a Transaction Token the deployment profile, explicitly permits an unbound output.  A grant profile that requires binding to a valid proof's key, as {{Section 9.11.1.1 of I-D.ietf-oauth-identity-assertion-authz-grant}} does for an ID-JAG, requires sender-constrained output.  For DPoP, a `token_type` of `Bearer` tells the client that the access token is not DPoP-bound, and a client that needs DPoP protection discards the response ({{Section 5 of RFC9449}}).  That signal does not reveal an omitted certificate binding, because a client presents a certificate-bound access token as {{RFC6750}} describes ({{Section 3 of RFC8705}}).  A missing required proof, an invalid proof, and a valid proof that fails an input's own binding remain errors under [Error Responses](#actor-profile-error-responses).

A confirmation member such as `act.cnf` is permitted as extension data under [Actor Object Structure](#actor-object-structure) and has no proof-of-possession semantics under this profile.  It remains unchanged in an inherited actor object under [Determine the Output Chain](#determine-output-chain).  After further delegation, an inherited confirmation value can therefore differ from the current token's top-level `cnf` claim; this profile imposes no equality check between them.

# JWT Assertion Grants {#jwt-assertion-grants}

When [Applicability](#applicability) requires actor-profile conformance or the issuer elects to conform ([Delegation Chains](#delegation-chains)), this section applies when an AS directly redeems a JWT assertion grant that carries an `act` claim, or receives any JWT assertion grant as a Token Exchange `subject_token`.  These requirements apply to JWT authorization grants under {{RFC7521}} and {{RFC7523}}, including ID-JAG {{I-D.ietf-oauth-identity-assertion-authz-grant}}.  Direct redemption uses the `jwt-bearer` grant type ({{RFC7523}}) or, for a DPoP-bound grant, the `jwt-dpop` grant type ({{I-D.parecki-oauth-jwt-dpop-grant}}), which {{Section 4.4 of I-D.ietf-oauth-identity-assertion-authz-grant}} requires for a DPoP-bound ID-JAG.  The grant profile defines issuance and exchange; this document defines actor representation and delegation processing.  Actor claims in JWT client authentication assertions are outside the scope of this document.

## Validate the Assertion {#jwt-assertion-grants-processing}

The AS validates the assertion per {{Section 3 of RFC7523}}.  The `jti` claim is REQUIRED, although {{Section 3 of RFC7523}} makes it optional.  The AS MUST recognize an assertion grant by validation rules that its grant profile or, absent one, the AS's agreement with the issuer defines and that keep the grant distinct from other kinds of JWT ({{Section 3.12 of RFC8725}}), such as the explicit `typ` `oauth-id-jag+jwt` for an ID-JAG.

## Validate Delegation When an Actor Is Present {#grant-delegation}

When the grant carries `act`:

1.  The AS MUST verify that local policy trusts the assertion's `iss` as an authority to assert delegation from `sub` to the actor identified by the outermost (`act.iss`, `act.sub`) pair; otherwise, it MUST reject with `invalid_grant`.  This step decides only whether the issuer may assert that delegation; step 2 applies the delegation check for this request.

    An assertion grant is self-issued when its `iss` identifies the entity that its outermost (`act.iss`, `act.sub`) pair identifies; an `iss` equal to `act.iss` alone does not make a grant self-issued.  The AS determines whether a grant is self-issued from trusted issuer and namespace information, because `act.sub` is scoped by `act.iss`; string equality of `iss` and `act.sub` alone is not sufficient.  A grant that is not self-issued is still accepted only when the issuer trust check above establishes the issuer's authority to assert this delegation.  The AS MUST reject a self-issued assertion grant with `invalid_grant` unless another specification or local policy enables it.  Accepting one is outside the interoperable scope of this document; [Self-Issued Authorization Grants](#security-self-issued-grants) gives the security controls such a deployment needs to establish independently.

2.  The AS MUST validate the assertion's `act` claim under [Validate the Inbound Chain](#validate-inbound-chain) and apply the delegation check in the matching row of [Issued Actor Chain by Request](#output-chain-rules) (on direct redemption, which establishes no new actor, the preserved-chain row), treating the assertion as the carrier token and rejecting input-validation failures with `invalid_grant`; an `act` object without `iss` is handled under [Actor Object Structure](#actor-object-structure) instead.

3.  The assertion is pre-chained when its `act` object contains a nested `act` object, or when an omission marking that the AS recognizes ([Omitting Prior Actors](#omit-prior-actors)) shows that prior actors were omitted; either condition indicates that the asserted actor is itself a delegatee.  If the assertion is pre-chained and the AS does not accept pre-chained assertions, the AS MUST reject the request with `invalid_grant`.

## Verify Grant Binding and Prevent Replay {#grant-binding-replay}

**Verify the grant's binding.**  When the grant profile or local policy requires a DPoP- or mTLS-bound grant, the assertion MUST carry the matching top-level `cnf` member: `cnf.jkt` for DPoP or `cnf.x5t#S256` for mTLS.  If that member is absent, the AS rejects the request with `invalid_grant`.

When the grant carries a top-level `cnf.jkt` or `cnf.x5t#S256`, the AS MUST verify the request's proof against that member as the upstream issuer set it, and MUST NOT substitute a locally registered key or certificate.  If the required proof is absent, or a valid proof does not match that member, the AS MUST reject the request: with `invalid_grant` for a mismatch, and for an absent proof with the missing-proof error that [Error Responses](#actor-profile-error-responses) gives.

For DPoP, an AS that supports the `jwt-dpop` grant type rejects, with `invalid_grant`, a `jwt-bearer` request that redeems a grant carrying `cnf.jkt`, whether or not the request carries a DPoP proof ({{Section 5.2 of I-D.parecki-oauth-jwt-dpop-grant}}).  For a request that presents a grant carrying `cnf.jkt` and is not rejected under the preceding sentence, the proof MUST be valid per {{Section 4.3 of RFC9449}}.  The `ath` claim does not apply at the token endpoint, so the AS MUST accept a proof without it.  The AS compares the JWK SHA-256 thumbprint of the proof's public key with `cnf.jkt` ({{Section 6.1 of RFC9449}}), as {{Section 4.3 of RFC9449}} checks the proof's key against an access token's binding.

**Bind the output of a directly redeemed unbound grant.**  When the AS directly redeems a grant that carries `act` but no top-level `cnf`, [Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation) governs whether it can sender-constrain the issued token and when it rejects the request.  If the AS verifies proof of possession of a key or certificate in the request, establishes that key or certificate as the outermost actor's, and either the request asks for a sender-constrained token or local policy requires one, the AS MUST issue a token bound to that key or certificate.  This narrows {{Sections 9.11.1.2.3 and 9.11.2.2 of I-D.ietf-oauth-identity-assertion-authz-grant}}, which let the AS choose either token type for an ID-JAG without `cnf`.

**Prevent replay.**  The AS has accepted a validated (`iss`, `jti`) pair once it has issued a token for that assertion: a request that fails, including one whose required proof is absent or does not match, does not consume the pair, and where the pair is single-use, concurrent requests cannot both consume it.

| Grant | Replay rule |
|-------|-------------|
| No enforced grant-level sender constraint | The AS MUST reject with `invalid_grant` an assertion whose validated (`iss`, `jti`) pair it has already accepted, for as long as the assertion remains acceptable, including any allowed clock skew. |
| The AS validates the request's proof of possession against the assertion's top-level `cnf` claim, as specified above | Replay prevention on the validated (`iss`, `jti`) pair adds defense in depth.  Any permitted reuse requires validation of that binding on each redemption. |
{: title="Replay Rules by Grant Binding"}

A grant in the first row is therefore single-use under this profile, including an ID-JAG that {{Section 4.4.4 of I-D.ietf-oauth-identity-assertion-authz-grant}} would let a client re-submit.  A proof used only for client authentication or to bind the issued token is not a grant-level sender constraint.  Reuse of a grant in the second row remains subject to the applicable grant profile's single-use requirements and, for a self-issued grant, to those in [Self-Issued Authorization Grants](#security-self-issued-grants).

# Token Exchange Processing {#token-exchange-processing}

This section defines input processing and presenter transitions for Token Exchange {{RFC8693}}.  [Error Responses](#actor-profile-error-responses) applies to all paths in this section.

When [Applicability](#applicability) requires actor-profile conformance for a Token Exchange request ({{RFC8693}}), or the AS elects to issue a profile-conforming output for it ([Delegation Chains](#delegation-chains)), and the request presents a `subject_token` or `actor_token` of a type defined in this section or, at an AS that implements it, by a companion profile, the AS MUST apply the following steps.  They do not change the processing of requests to which this profile does not apply.  For a type defined in this section, the AS uses the rules in the input type's subsection and, for a `subject_token`, its entries in [Subject Token Rules by Type](#subject-token-rules); for a type that a companion profile defines, it uses that profile.  Steps 1 and 2 apply to each input; steps 3 and 4 apply to the request.

1.  **Validate the input.**  The AS MUST validate the input as its subsection specifies.  Where the input's subsection gives an issuer trust check, the AS MUST verify that the input's issuer is trusted under local policy as that check states.  The AS MUST reject a failure of either check as [Error Responses](#actor-profile-error-responses) specifies.

2.  **Establish the input's state.**

    *  For a `subject_token`, the AS MUST establish the state in its "Establishes" entry, each item when present, from the validated token or, for a [refresh token](#refresh-tokens), from trusted refresh-token state.  A chain recorded for a refresh token's grant is an inbound chain, like a chain carried in `act`, and the AS MUST carry any omission marking recorded with that chain into the issued token, except as [Omitting Prior Actors](#omit-prior-actors) permits.
    *  For an `actor_token`, the AS MUST derive the new outermost actor, and relate it to any `subject_token` chain, as specified in [Validate the Actor Token](#actor-tokens).

3.  **Determine the presenter.**  For a delegated request, the AS selects one transition under [Determine the Presenter and Binding](#token-exchange-presenter-model); otherwise, it applies that section's rules for a non-delegated exchange.  In either case, the proof requirements of the request's input types apply.

4.  **Limit scope and issue the token.**  The AS can reduce scope under local policy.  The effective scope of the issued token MUST NOT exceed the `subject_token`'s "Scope ceiling" entry, if any.  [Token Issuance](#token-issuance) governs the issued token.  [TTS Request Processing](#transaction-token-output-rules) replaces this step at a TTS for the `subject_token` types it covers.

## Validate the Subject Token {#token-exchange-input-processing}

Each subsection below gives a `subject_token` type's validation, its issuer trust check if it has one, and its other rules.  For each `subject_token` input, the state it establishes, whether it allows presenter continuation and rebind ([Determine the Presenter and Binding](#token-exchange-presenter-model)), and its scope ceiling:

| Input | Establishes | Continuation | Rebind | Scope ceiling |
|---|---|---|---|---|
| JWT assertion grant | `sub`, `sub_profile`, top-level `cnf`, `act` | Allowed | Prohibited if bound; otherwise allowed | Its `scope` claim when present, otherwise what its direct redemption would authorize |
| JWT access token | `sub`, `sub_profile`, top-level `cnf`, `act` | Allowed | Supersedes its binding | Its effective scope |
| Transaction Token | `sub`, `sub_profile`, top-level `cnf`, `act` | Allowed | Supersedes its binding | The authority it represents |
| ID Token | `sub` only; no chain | Not allowed | Allowed; no binding | The subject's authority under local policy; an `actor_token`'s scope can only restrict that authority |
| Refresh token | `sub`, recorded chain | Not allowed | Requires proof of its binding | Its authorized scope |
{: #subject-token-rules title="Subject Token Rules by Type"}

### JWT Assertion Grant {#jwt-assertion-grant-as-subject-token}

A JWT assertion grant `subject_token` uses `subject_token_type=urn:ietf:params:oauth:token-type:jwt` or a token type that its grant profile defines, such as `urn:ietf:params:oauth:token-type:id-jag` for an ID-JAG, and is validated under [JWT Assertion Grants](#jwt-assertion-grants), with the error codes that [Error Responses](#actor-profile-error-responses) gives on this path.  That validation includes its issuer trust check.  A grant profile's redemption rules also apply on this path: for an ID-JAG, the AS applies {{Section 4.4.1 of I-D.ietf-oauth-identity-assertion-authz-grant}}, including its `tenant`, `client_id`, and `resource` rules, and the issued token stays within the resources that the ID-JAG permits.  Its `aud` rule limits acceptance to the Resource Authorization Server that the ID-JAG names, so a TTS accepts an ID-JAG only when it is that Resource Authorization Server, and its `client_id` rule requires the requesting client to be the client that the ID-JAG names, including on presenter rebind.  On Token Exchange, when the AS declines a requested `resource` that the ID-JAG permits, it uses `invalid_target` ([Common Issuance Rules](#common-issuance)); when the request names no `resource`, the AS can issue for a subset of the ID-JAG's resources, as {{Section 4.4.1 of I-D.ietf-oauth-identity-assertion-authz-grant}} permits.  Any other condition for which {{Section 4.4.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} gives `invalid_grant` or `access_denied` on direct redemption uses `invalid_request` on Token Exchange ({{Section 2.2.2 of RFC8693}}).  In presenter continuation, the proof checks in [Verify Grant Binding and Prevent Replay](#grant-binding-replay) apply.

The AS MUST reject presenter rebind of a DPoP- or mTLS-bound assertion grant with `invalid_request`; {{Section 9.11.1 of I-D.ietf-oauth-identity-assertion-authz-grant}} likewise requires proof of a DPoP-bound ID-JAG's key whenever the ID-JAG is used.  A grant without an enforced grant-level sender constraint is single-use under [Verify Grant Binding and Prevent Replay](#grant-binding-replay), including on rebind.

### JWT Access Token {#jwt-access-token-as-subject-token}

A JWT access token `subject_token` uses `subject_token_type=urn:ietf:params:oauth:token-type:access_token`.  Validation follows {{Section 4 of RFC9068}} for its `typ` header, signature, `iss`, and `exp`, and {{RFC7519}} for `nbf` when present; the token carries the `sub` and `jti` claims that {{Section 2.2 of RFC9068}} requires.  The issuer trust check is that local policy trusts its issuer for its delegation chain.  The AS MUST reject the request with `invalid_request` unless at least one value in the token's `aud` identifies an audience that local policy permits the requester to use in a subject token from that issuer. For example, a resource server can be authorized to exchange tokens addressed to its own API. The AS MUST NOT reject a token solely because `aud` omits the AS's token endpoint URI.

### Transaction Token {#txn-token-as-subject-token}

A Transaction Token `subject_token` uses `subject_token_type=urn:ietf:params:oauth:token-type:txn_token`.  The AS validates its signature, `aud`, and `exp` per {{I-D.ietf-oauth-transaction-tokens}}, and the issuer trust check is that local policy trusts the issuing TTS, identified as [Transaction Token Claims](#transaction-tokens) specifies.  In step 3 of [Token Exchange Processing](#token-exchange-processing), the AS uses the presenter-proof mechanism defined by the deployment profile; {{I-D.ietf-oauth-transaction-tokens}} defines none.

When a Transaction Token `subject_token` is used for presenter rebind ([Determine the Presenter and Binding](#token-exchange-presenter-model)), the AS or TTS MUST reject the request with `invalid_request` unless local policy permits the authenticated requester to exchange Transaction Tokens from that TTS for that token's audience and any transaction context that the deployment profile names.  A Transaction Token's `aud` identifies a trust domain ({{Section 9.2 of I-D.ietf-oauth-transaction-tokens}}), so `aud` alone does not establish that permission.

The `req_wl` claim identifies the workload that requested the Transaction Token from the TTS.  For a JWT access token output, the AS MAY use `req_wl` for audit or local policy decisions but MUST NOT carry it forward into the issued JWT access token.  When the AS cannot determine the authority the Transaction Token represents in the output's scope vocabulary, it MUST reject the request, as {{Section 13.14 of I-D.ietf-oauth-transaction-tokens}} requires of a TTS, with the `invalid_scope` error code, which this document assigns.  Other Transaction Token field semantics remain defined by {{I-D.ietf-oauth-transaction-tokens}}, {{RFC8693}}, and local policy.

### OpenID Connect ID Token {#id-tokens}

An OpenID Connect ID Token {{OpenID.Core}} `subject_token` uses `subject_token_type=urn:ietf:params:oauth:token-type:id_token`.  The AS validates it per {{OpenID.Core}} and local policy.  It identifies an authenticated user in `sub` and the relying party in `aud` (and possibly `azp`).  Neither `aud` nor `azp` by itself establishes delegation; any actor comes from a source that [Delegation Chains](#delegation-chains) lists, such as `actor_token` or, under [Authorized Actor Claim](#may-act), the authenticated client.

The AS MUST verify that the ID Token's `aud` contains a value that identifies the authenticated client under [Identifier Reconciliation](#identifier-reconciliation), as {{Section 4.3.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} requires for an ID-JAG.  It MUST reject the request with `invalid_request` when the client is not authenticated or no `aud` value identifies it.  This document defines no actor chain for an ID Token, so the AS MUST reject an ID Token `subject_token` that carries `act` with `invalid_request`.

### Refresh Token {#refresh-tokens}

A refresh token `subject_token` uses `subject_token_type=urn:ietf:params:oauth:token-type:refresh_token`.  The AS MUST obtain its subject, authorized scope, and any `act` chain recorded for its grant from trusted refresh-token state, not from claims in the token (step 2 of [Token Exchange Processing](#token-exchange-processing)); that subject becomes `sub` in the issued token.  A refresh token MUST NOT be treated as a portable cross-domain delegation artifact or used as `actor_token`.  Client binding and cross-client presentation policies remain deployment-specific.

The AS MUST validate the refresh token through its token store or other trusted refresh-token state; signature validation alone is insufficient, and an expired, revoked, or otherwise invalid token fails validation.  The AS MUST NOT accept a refresh token that another AS issued; cross-AS refresh-token exchange is outside the scope of this document.

The AS MUST verify that the requesting client or authenticated presenter is authorized to use the refresh token under the refresh token's client-binding, sender-constraint, rotation, and cross-client presentation policy.  If the requester is not authorized to use the refresh token, the AS MUST reject the request with `invalid_request`.  This check also applies on presenter rebind.  If that policy requires a DPoP proof with one key and the request also needs a DPoP proof with a different key, either for a DPoP-bound output that applicable policy requires or for another input's binding, one request cannot carry both proofs ({{Section 4.3 of RFC9449}}), and the AS MUST reject the request with `invalid_request` unless a companion profile that it implements defines how to convey and validate both.

Whether an AS issues refresh tokens for delegated JWT assertion grant requests, how it revokes them, and whether their later use requires re-presenting upstream delegation artifacts remain deployment-specific.

## Validate the Actor Token {#actor-tokens}

This profile defines three JWT-based `actor_token` credential types, each a direct credential: one that identifies the acting party in its own top-level `sub` (rule 1 below).

The following rules apply to every `actor_token` type in this section and to every `actor_token` type that a companion profile defines:

1.  The credential MUST identify the acting party in its top-level `sub`.  If it carries `act`, the AS MUST reject with `invalid_request`.
2.  After validating the credential, the AS MUST use its `sub` as the new outermost `act.sub` and set `act.iss` to that identifier's namespace context: for a JWT client assertion, the issuer identifier of the AS at which the client is registered; for a WIMSE workload identity credential, whether or not it carries `iss`, the Workload Identifier Origin, its scheme and trust domain ({{Section 4.6 of I-D.ietf-wimse-identifier}}), of its `sub` after the normalization that {{Section 4.3 of I-D.ietf-wimse-identifier}} requires for comparison, such as `wimse://example.com` for `wimse://example.com/specific-workload`, with `act.sub` set to that normalized `sub` and the issuer trust check of [Workload Identity Credential](#workload-identity) unchanged; for another workload identity credential, its `iss` or, when `iss` is absent, the namespace that its workload-credential profile defines, and the AS MUST reject with `invalid_request` a credential that has neither; for a JWT access token, its `iss`.  Whenever the AS sets `act.iss` for an actor whose `act.sub` is a `client_id`, as for a JWT client assertion, on the [`may_act`](#may-act) path, or for an actor that a client registration or consent record identifies ([Other Grants and Refresh Tokens](#delegated-token-issuance)), the pair MUST identify one actor across every tenant that the AS serves: an AS whose client identifiers are unique only within a tenant sets `act.iss` to an identifier of that tenant's client namespace instead of its issuer identifier, and an AS that has not configured such an identifier MUST reject a request that requires that client as actor with `actor_unauthorized`.  An actor whose pair the AS derived from a `client_id` identifies that client under [Identifier Reconciliation](#identifier-reconciliation).  An actor credential whose issuer scopes `sub` by tenant, such as a JWT access token from a multi-tenant AS, establishes a new actor only when local policy maps it to a pair that identifies one actor across that issuer's tenants, which the AS then uses as (`act.iss`, `act.sub`) in place of the values above; otherwise, the AS MUST reject the request with `invalid_request`.
3.  If the `subject_token` carries a chain, the new actor becomes the outermost actor and presenter, and it can differ from the inbound outermost actor.  Local policy MAY require the actor established by the `actor_token` to identify the same entity as the inbound outermost actor.  When policy requires this match, the AS MUST reject the request with `invalid_request` if it cannot establish equivalence under [Identifier Reconciliation](#identifier-reconciliation).

The steps in [Delegation Chains](#delegation-chains) govern nesting of the `subject_token` chain.

JWT access tokens use `actor_token_type=urn:ietf:params:oauth:token-type:access_token` ([JWT Access Token](#jwt-access-token-as-actor-token)).  Client assertions per {{RFC7523}} ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)) and workload identity credentials ([Workload Identity Credential](#workload-identity)) both use `actor_token_type=urn:ietf:params:oauth:token-type:jwt`.  A JWT `actor_token` (`actor_token_type=urn:ietf:params:oauth:token-type:jwt`) is a client assertion when it is also presented as a `client_assertion` of type `urn:ietf:params:oauth:client-assertion-type:jwt-bearer` and its `sub` equals the authenticating client's `client_id`, or when its `iss` and `sub` both equal the authenticated client's `client_id` ({{Section 5.2 of RFC7521}}).  It is a workload identity credential when it matches a workload-credential profile that the AS supports ([Workload Identity Credential](#workload-identity)).  The AS MUST reject the request with `invalid_request` unless exactly one supported actor-credential profile applies.  These selection rules apply only to `actor_token`.

JWT assertion grants identify the subject of delegation and are unsuitable as actor credentials.

### JWT Client Assertion {#jwt-client-assertion-as-actor-token}

A JWT client assertion per {{RFC7523}} presented as `actor_token` establishes an OAuth client's own identity as the acting party.  Its `sub` is the client's `client_id` ({{Section 3 of RFC7523}}), and this profile requires that its `iss` also be the `client_id` ({{Section 5.2 of RFC7521}}) and that the client sign the assertion with its private key.  A principal distinct from the OAuth client needs a different actor credential type, such as a workload identity credential ([Workload Identity Credential](#workload-identity)), whose `sub` names that principal.

The AS validates the client assertion per {{RFC7523}}.  The AS MUST verify that the client assertion's `iss` is a client registered with the AS, that `sub` equals that client's `client_id`, and that local policy permits that client's assertion to be used as an actor credential.  If not, or if a client assertion that is not also the request's `client_assertion` fails validation per {{RFC7523}}, the AS MUST reject the request with `invalid_request`.

Two usage patterns arise:

*  A single client assertion is presented as both `client_assertion` and `actor_token`, making the authenticated client explicit in the issued token's `act` chain.  The AS MAY derive the actor identity from the client authentication it already performed instead of validating the `actor_token` again; either way, the checks in the preceding paragraph apply, and the AS MUST NOT reject the `actor_token` as a replay of the request's `client_assertion`.
*  The client authenticates by another method (for example, `client_secret` or mTLS) and presents a separate client assertion naming itself as `actor_token`.

### Workload Identity Credential {#workload-identity}

A workload identity credential is a JWT whose `sub` identifies a software workload, such as a service or agent; presented as `actor_token`, it establishes that workload as the acting party.  WIMSE credentials are defined in {{I-D.ietf-wimse-workload-creds}}.  The AS validates it per its type specification, and the issuer trust check is that local policy trusts its issuer for the workload's identity.

For WIMSE workload identity credentials ({{I-D.ietf-wimse-workload-creds}}), validation follows the rules defined in that specification.  The issuer is identified by `iss` or, for a WIMSE credential without `iss` ({{Section 5.1 of I-D.ietf-wimse-workload-creds}}), by the trust anchors configured for the trust domain of its `sub` ({{Section 3 of I-D.ietf-wimse-workload-creds}}).

The AS MUST validate any proof the workload-credential profile requires, such as a WIMSE Workload Proof Token (WPT, {{I-D.ietf-wimse-wpt}}) per its specification, whether or not the output token is sender-constrained.  When a WPT accompanies a request whose `actor_token` is a workload identity credential, the AS MUST reject the request with `invalid_request` unless that credential is the one whose hash the WPT's `wth` claim carries ({{Section 2 of I-D.ietf-wimse-wpt}}).  When the request uses this credential to establish a sender-constrained output token in presenter-rebind mode, the AS MUST also validate the proof that the output's binding requires, made with the confirmation key in the credential's `cnf` claim (`cnf.jwk` for a WIMSE credential).  For a DPoP-bound JWT access token or JWT assertion grant, that proof is a DPoP proof over the token endpoint URI ({{Section 5 of RFC9449}}), and the AS binds the output with a top-level `cnf.jkt` for that key ({{Section 6.1 of RFC9449}}); a WPT validates the credential but does not establish that binding.  For a Transaction Token, the deployment profile defines the proof, which can be the WPT.

### JWT Access Token {#jwt-access-token-as-actor-token}

A non-delegated JWT access token presented as `actor_token` establishes a service or workload as the acting party; its top-level `sub` identifies the acting party, as rule 1 of [Validate the Actor Token](#actor-tokens) requires.

Validation follows {{RFC9068}}, and the issuer trust check is that local policy trusts its issuer for the acting party's identity.  The AS MUST reject the request with `invalid_request` unless at least one `aud` value identifies an audience that the AS accepts for actor credentials, such as a configured logical audience.  The AS MUST NOT reject the actor token solely because its `aud` omits the AS's token endpoint URI.  A JWT access token without top-level `cnf` is accepted as `actor_token` only when its `sub` corresponds to the authenticated client under [Identifier Reconciliation](#identifier-reconciliation); otherwise, the AS MUST reject the request with `invalid_request`.  When the credential carries top-level `cnf`, [Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation) requires proof for that binding, whether or not the output token is sender-constrained.

## Authorized Actor Claim {#may-act}

The `may_act` claim ({{Section 4.4 of RFC8693}}) pre-authorizes a specific party to act on behalf of the subject in a subsequent Token Exchange.  This document defines limited use of `may_act` as a delegation-authorization input when actor identity is established by other means: when present in a validated `subject_token`, it MAY satisfy the delegation-authorization check in [Determine the Output Chain](#determine-output-chain) without a separately pre-registered grant.  The `may_act` claim is never itself the source of actor identity, and it MUST NOT be propagated into any output token.

Two preconditions apply regardless of how the Token Exchange request is structured:

1.  The `subject_token` issuer is trusted under local policy to assert `may_act` on behalf of the subject.
2.  The canonical `may_act` identifier matches the derived actor identity under [Identifier Reconciliation](#identifier-reconciliation), using the `subject_token`'s validated tenant context, if any.

The canonical `may_act` identifier is (`may_act.iss`, `may_act.sub`) when `may_act` carries `iss`, and (`subject_token.iss`, `may_act.sub`) when only the `subject_token` carries `iss`. When neither carries `iss`, the claim has no canonical identifier and cannot meet the second precondition.

If `may_act.iss` is present but is not a valid StringOrURI, the AS MUST NOT use that `may_act` claim to authorize delegation and MUST NOT fall back to `subject_token.iss`.

**With an `actor_token`.**  The AS derives (`act.iss`, `act.sub`) under the credential's type-specific rules and reconciles that pair with the canonical `may_act` identifier.  When `may_act` is absent, unusable, or does not meet both preconditions, the delegation check in [Determine the Output Chain](#determine-output-chain) rests on another independent delegation basis, such as a pre-registered grant, a consent record, or an applicable policy rule.

**Without an `actor_token`, at an AS other than a TTS.** Before considering the `may_act` path, the AS checks whether continuation is available under [Determine the Presenter and Binding](#token-exchange-presenter-model). If continuation is available, the `subject_token` carries a validated inbound actor chain, and the request meets the evidence requirements of either continuation row, the AS MUST apply that row even when `may_act` names the authenticated client. For other requests, the AS decides under local policy whether the request requires the authenticated client to become a new actor, for example because local policy lets that client obtain tokens for the subject only as a delegate.

*  If the request requires a new actor, the AS MUST reject the request with `actor_unauthorized` unless the `subject_token` carries a `may_act` claim that meets both preconditions above.
*  Otherwise, the AS can still use the `may_act` path when `may_act` meets both preconditions, and a `may_act` claim that names another party does not by itself prevent an otherwise permitted exchange that establishes no new actor.

On the `may_act` path (without an `actor_token`, at an AS other than a TTS), the authenticated client becomes the new actor.  The requesting client MUST be a confidential client that has authenticated in the request.  If the request requires a new actor and the client is a public client, the AS MUST reject the request with `actor_unauthorized`; a request that requires no new actor is not rejected merely because its `subject_token` carries `may_act`.  The AS reconciles the authenticated client with the canonical `may_act` identifier and sets `act.sub` to the client's `client_id`.  The AS MUST set `act.iss` as rule 2 of [Validate the Actor Token](#actor-tokens) requires for a JWT client assertion.  The authenticated client is then the new presenter in presenter-rebind mode ([Determine the Presenter and Binding](#token-exchange-presenter-model)), and a sender-constrained output is bound to the key or certificate the client demonstrates in the request.

## Determine the Presenter and Binding {#token-exchange-presenter-model}

A delegated Token Exchange establishes a new actor or carries an inbound `act` chain.

For a non-delegated exchange, the AS applies {{RFC8693}} and local policy. The requester MUST prove possession of any top-level binding on the subject token. If the AS knows that AS policy, the client's registration, or resource policy requires explicit delegation for this request, the AS MUST reject the exchange with `actor_unauthorized`, subject to the error precedence in [Error Responses](#actor-profile-error-responses).  The AS MAY also reject a non-delegated exchange with `actor_unauthorized` for other actor-policy reasons.  If the AS issues a token for the non-delegated exchange, it omits `act`.

If a delegated request meets no transition, the AS or TTS MUST reject it with `invalid_request`. If a request supplies an `actor_token`, carries inbound delegation, or requires the authenticated client to become a new actor ([Authorized Actor Claim](#may-act)), the AS MUST NOT issue a non-delegated token when any check on the actor, its proof, or the delegation relationship fails. [Error Responses](#actor-profile-error-responses) gives the error codes and their precedence.

For a delegated request, the AS MUST apply exactly one transition below.  Continuation is available only for a `subject_token` whose "Continuation" entry in [Subject Token Rules by Type](#subject-token-rules) is "Allowed", and only when no [source of a new actor](#delegation-chains) establishes a new presenter.

| Transition | Required evidence | Output presenter and binding |
|------------|-------------------|------------------------------|
| Presenter continuation (bound) | Requester MUST prove possession of the subject token's top-level binding. | Same presenter. A sender-constrained output retains the binding. |
| Presenter continuation (bearer) | Subject token has no top-level binding, and the authenticated requester matches the outermost (`act.iss`, `act.sub`) under [Identifier Reconciliation](#identifier-reconciliation). | Same presenter, bearer output. If the applicable grant, profile, or policy requires sender-constrained output, the issuer MUST reject the request with `invalid_request`. |
| Presenter rebind | A [source of a new actor](#delegation-chains) establishes the new presenter, and the `subject_token`'s type permits rebind. The issuer MUST validate any presenter proof required by the deployment, including for bearer output. | New presenter. For a sender-constrained output, the issuer MUST verify the new presenter's proof and bind the output to that key or certificate if it is established as the new actor's ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)). |
{: #presenter-transitions title="Presenter Evidence and Output Binding"}

On bound continuation, after verifying the input binding, the issuer MAY issue a bearer output only when local policy permits removing the sender constraint and the applicable grant, request, and output-token rules permit bearer issuance for this exchange.

[Determine the Output Chain](#determine-output-chain) gives the issued `act`, a separate decision from the transition.  When a source of a new actor establishes exactly the inbound outermost actor's (`act.iss`, `act.sub`) pair, the request is a presenter rebind, and the issued `act` follows the first row of that section's table rather than adding a duplicate hop.

The "Rebind" entry in [Subject Token Rules by Type](#subject-token-rules) gives each `subject_token` type's rebind behavior; a binding that rebind supersedes requires no proof from the prior presenter.  For a type that a companion profile defines, that profile states whether rebind is prohibited, requires proof of the input's binding, or supersedes that binding.  Rebind changes only the output presenter: the requester still meets the `subject_token` type's conditions for using it, such as a refresh token's sender constraint ([Refresh Token](#refresh-tokens)).  On a presenter rebind, including on the [`may_act`](#may-act) path, the issuer MAY upgrade a bearer input, an ID Token, or a refresh token to a sender-constrained output, with the proof and binding that the rebind row of [Presenter Evidence and Output Binding](#presenter-transitions) requires.  The presence of `may_act` alone does not enable an upgrade.

# Token Issuance {#token-issuance}

These rules apply to every token an AS issues under this profile, whether after [JWT Assertion Grants](#jwt-assertion-grants), after [Token Exchange Processing](#token-exchange-processing), or on another grant.  [TTS Request Processing](#transaction-token-output-rules) adds the rules for Transaction Tokens.

## Common Issuance Rules {#common-issuance}

After validating the inputs for the applicable grant, the issuer MUST apply the following rules to the output:

* Preserve the subject; the issuer MUST NOT substitute a different subject. The issuer MUST NOT translate `sub` into a different namespace unless local policy establishes that both identifiers refer to the same subject ([Subject Namespace Translation](#subject-namespace-translation)).
* Apply the steps in [Delegation Chains](#delegation-chains) to determine `act`. The issuer vouches for an actor it derives from an `actor_token`; the output alone does not establish whether the `subject_token` issuer endorsed that actor.
* For `sub_profile` ([Actor Object Structure](#actor-object-structure)):
  * If the issuer includes a top-level `sub_profile`, set it per {{Section 4.2 of I-D.mora-oauth-entity-profiles}}; it classifies only `sub`.  An issuer that carries a trusted inbound top-level `sub_profile` into the issued token MUST preserve the values it does not recognize.
  * An issuer that processes actor classification ({{I-D.mora-oauth-entity-profiles}}) MUST validate inbound `sub_profile` values, at the top level and in inherited actor objects, against that specification's syntax and MUST reject malformed values.
  * Such an issuer MUST also reject a top-level or outermost-actor value that the applicable registry, a deployment-specific allowed set, or the local policy for the issued token disallows.  It does not apply this check to inner actors, which are prior-actor context ([Validate the Inbound Chain](#validate-inbound-chain)).
  * Such an issuer MUST preserve unrecognized but syntactically valid values that it carries forward.
* For a delegated output, set top-level `cnf` only to a key or certificate established as the outermost actor's ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)). For a sender-constrained delegated Token Exchange output, set it according to [Determine the Presenter and Binding](#token-exchange-presenter-model). In all other cases, subject to the first sentence, apply the grant or token specification and its proof mechanism (for example, {{Section 9.11.1.1 of I-D.ietf-oauth-identity-assertion-authz-grant}} for an ID-JAG).
* The issuer MAY preserve inbound client identifiers as the output profile or local policy permits, except that a JWT access token's `client_id` identifies the client that requested it ({{Section 4.3 of RFC8693}}). They MUST retain their client-identity meaning.
* For Token Exchange, issue for every requested `audience` and `resource` or reject with `invalid_target`, unless the output specification permits a subset, as {{Section 4.3.3 of I-D.ietf-oauth-identity-assertion-authz-grant}} does for ID-JAG resources; this narrows {{Section 2.2.2 of RFC8693}}, which only recommends `invalid_target`. Other grants follow {{Section 2.2 of RFC8707}}.

## Effective Scope {#effective-scope}

When issuing a JWT access token, or issuing a JWT assertion grant through Token Exchange, the AS can reduce scope under local policy. If that reduction leaves no scope before actor-based restrictions, it MUST reject with `invalid_scope`.

The AS can further restrict scope using the subject and the outermost actor, identified by its (`act.iss`, `act.sub`) pair, or using `act.sub_profile`, and returns the resulting `scope` as {{Section 5.1 of RFC6749}} or, for Token Exchange, {{Section 2.2.1 of RFC8693}} requires. If no scope remains after these actor-based restrictions, it MUST reject with `actor_unauthorized` when the actor is categorically unauthorized for the scope that remained before them, for example because its entity type is prohibited, or with `invalid_scope` for other causes, such as an actor scope ceiling that excludes the requested values. Transaction Token scope follows [TTS Request Processing](#transaction-token-output-rules).

## JWT Assertion Grant Output {#jwt-assertion-grant-issuance}

An AS that issues a JWT assertion grant under this profile, including in response to a Token Exchange `requested_token_type` of `urn:ietf:params:oauth:token-type:jwt` or a compatible profile of that type such as `urn:ietf:params:oauth:token-type:id-jag` {{I-D.ietf-oauth-identity-assertion-authz-grant}}, MUST apply [Common Issuance Rules](#common-issuance) and [Effective Scope](#effective-scope), and MUST issue a JWT authorization grant per {{RFC7523}} that carries a `jti` for replay prevention ([Verify Grant Binding and Prevent Replay](#grant-binding-replay)) and, when the AS sender-constrains the grant, a top-level `cnf` identifying the binding: `cnf.jkt` per {{RFC9449}} for DPoP, or `cnf.x5t#S256` per {{RFC8705}} for mTLS.

Issuing such a grant is subject to AS configuration and, when the grant carries `act`, to the delegation check in [Determine the Output Chain](#determine-output-chain).

## JWT Access Token Output {#jwt-access-token-propagation}

A delegated JWT access token is a JWT access token {{RFC9068}} that carries an `act` claim conforming to [Actor Profile for Delegation](#actor-profile).

## Other Grants and Refresh Tokens {#delegated-token-issuance}

When an AS issues, outside Token Exchange, a JWT access token whose delegation rests on an independent delegation basis ([Delegation Chains](#delegation-chains)), it MUST establish that basis for the (subject, actor) pair before including `act`.  Examples include a pre-registered delegation grant, an explicit consent record, or a policy rule covering the acting party or a class of acting parties.

A client registration MAY supply the delegation basis only if it uniquely identifies one acting entity and the AS can derive the actor identifier from that registration alone. When the AS derives the new actor identifier from the client registration, it MUST set `act.iss` as rule 2 of [Validate the Actor Token](#actor-tokens) specifies for a JWT client assertion.

For the authorization code grant, when an independent delegation basis, such as authorization state, registration, consent, or local policy, establishes that the OAuth client is acting as a distinct actor for the resource owner, the issued token represents delegation and carries `act` as [Delegation Chains](#delegation-chains) requires, regardless of the requested scope.  The actor identity MUST derive from that delegation basis.  A sender-constrained output follows [Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation), which accepts a key-bound code as evidence when trusted authorization state identifies the client as the actor.  When a matching DPoP proof redeems a code bound to its key ({{Section 10 of RFC9449}}) and the AS establishes that key as the outermost actor's, any delegated access token it issues MUST be DPoP-bound to that key.  This narrows {{Section 5 of RFC9449}}, which lets an authorization server issue an access token that is not DPoP-bound.

An AS that issues a refresh token together with a token carrying `act` MUST record that chain for the grant as issued, with any marking of omitted actors ([Omitting Prior Actors](#omit-prior-actors)).  For the `refresh_token` grant ({{Section 6 of RFC6749}}), the AS MUST carry the `act` chain recorded for the grant, with any recorded marking, into the refreshed token unchanged or reject the request.  Whether the AS repeats either of two checks on a recorded chain is local policy: that local policy still trusts the issuer that asserted the recorded outermost actor's (`act.iss`, `act.sub`) pair to assert it, and that the chain is within the AS's current depth limits; expiry of a token that carried the chain does not affect the request.  The check in [Determine the Output Chain](#determine-output-chain) that a carried outermost actor does not identify the issued token's subject still applies.  A recheck that fails makes the refresh token unusable through its recorded delegation state, and the AS uses `invalid_grant` on the `refresh_token` grant and `invalid_request` on Token Exchange; a temporary failure that prevents a recheck is a server error ([Error Responses](#actor-profile-error-responses)).  A refreshed `act` claim, and any chain, actor object, or member that this document requires an issuer to carry unchanged, is unchanged when its parsed JSON value equals that of the recorded or inherited original, including every nested actor object and extension member; member order and whitespace can differ.  When the grant has a recorded `act` chain, a sender-constrained refreshed token follows [Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation), with the recorded outermost actor as the actor.  On the `refresh_token` grant, a DPoP proof asks for a DPoP-bound access token ({{Section 5 of RFC9449}}), including a proof that also proves the refresh token's binding.

# Transaction Token Service Processing {#transaction-token-service}

## Transaction Token Claims {#transaction-tokens}

A TTS is a specialized authorization server that issues short-lived Transaction Tokens under {{I-D.ietf-oauth-transaction-tokens}}. This profile applies the following claim rules.

`iss`:
: Identifies the TTS. A token carrying `act` MUST carry `iss`, although {{Section 9.2 of I-D.ietf-oauth-transaction-tokens}} makes `iss` optional, and recipients MUST reject it if `iss` is missing. A TTS MAY omit `iss` only if the token carries no `act` and all recipients know the issuer out of band; those recipients identify the issuer using the Transaction Token specification and local configuration.

`req_wl`:
: This claim provides TTS-level workload context and MUST NOT be treated as a substitute for `act.sub`; see [Actor Claim in Transaction Tokens](#actor-claim-in-transaction-tokens).

`cnf`:
: A Transaction Token sender-constrained under this profile MUST carry the presenter binding in the top-level `cnf` claim ({{RFC7800}}).  The deployment profile defines the confirmation method and how the presenter proves possession.

`act` (present exactly when the token represents delegation per [Delegation Chains](#delegation-chains)):
: Represents the current actor and any prior actors, and conforms to [Actor Object Structure](#actor-object-structure).  See [Actor Claim in Transaction Tokens](#actor-claim-in-transaction-tokens) for delegation semantics and the relationship between `act.sub` and `req_wl`.

### Actor Claim in Transaction Tokens {#actor-claim-in-transaction-tokens}

The TTS MUST NOT infer delegation solely because `sub` and `req_wl` differ. The subject is the original initiator. The outermost actor is the current actor for authorization. Inner actors are prior actors, each classified by its own `act.sub_profile` when present.

The `req_wl` claim identifies the requesting workload ({{Section 9.2 of I-D.ietf-oauth-transaction-tokens}}). On rebind, the TTS MUST establish under [Identifier Reconciliation](#identifier-reconciliation), before issuing the token, that `req_wl` and the new outermost (`act.iss`, `act.sub`) pair identify the same entity. On continuation, [TTS Request Processing](#transaction-token-output-rules) requires the requester to identify the same entity as the outermost actor when present. A recipient that relies on both identifiers to identify the presenter applies [Identifier Reconciliation](#identifier-reconciliation), which requires rejecting the token when they cannot be reconciled.

## TTS Request Processing {#transaction-token-output-rules}

When [Token Exchange Processing](#token-exchange-processing) applies to a request at a TTS, for a [JWT assertion grant](#jwt-assertion-grant-as-subject-token), [JWT access token](#jwt-access-token-as-subject-token), or [Transaction Token](#txn-token-as-subject-token) `subject_token`, the TTS MUST apply steps 1 through 3 of [Token Exchange Processing](#token-exchange-processing) (validating each input, establishing its state, and determining the presenter) and, in place of step 4, this section. The TTS MUST apply [Common Issuance Rules](#common-issuance) and [Transaction Token Claims](#transaction-tokens) when issuing or replacing the token.

The TTS authenticates the requester under {{Section 11.5 of I-D.ietf-oauth-transaction-tokens}}. The deployment profile supplies the presenter-proof mechanism. For delegated requests, the TTS applies [Determine the Presenter and Binding](#token-exchange-presenter-model) with these requirements:

* **Continuation.** The TTS MUST authenticate the requester as the current presenter. If the `subject_token` carries `act` and the requester does not identify the same entity as its outermost actor under [Identifier Reconciliation](#identifier-reconciliation), the TTS MUST reject the request with `invalid_request`.
* **Rebind.** The delegation check in [Determine the Output Chain](#determine-output-chain) applies to the new presenter for the requested transaction.

The TTS does not omit prior actors and carries forward any recognized omission marking ([Omitting Prior Actors](#omit-prior-actors)). For a replacement Transaction Token, the TTS MUST keep `sub` unchanged.  The TTS MUST reject the request with `invalid_request` if it cannot preserve the subject under [Common Issuance Rules](#common-issuance) or, for a replacement Transaction Token, cannot keep `sub` unchanged.  When issuing a replacement, the TTS maintains the requesting workload call chain ({{Section 13.15 of I-D.ietf-oauth-transaction-tokens}}). The output's `req_wl` identifies the requesting workload as described in [Actor Claim in Transaction Tokens](#actor-claim-in-transaction-tokens).

Transaction Token scope can use a different vocabulary from the input. The TTS MUST keep the requested scope within the authority of the subject token and reject the request if it cannot determine that authority ({{Sections 9.2, 13.6, and 13.14 of I-D.ietf-oauth-transaction-tokens}}), with the `invalid_scope` error code, which this document assigns. A replacement token cannot expand the scope of permitted actions ({{Section 13.15 of I-D.ietf-oauth-transaction-tokens}}).

# Resource Server Processing {#resource-server-processing}

## Validating Delegated Requests {#validating-delegated-requests}

An RS decides how to evaluate a JWT access token or Transaction Token as follows:

* A token that carries `act` is evaluated as delegated.
* A request subject to a delegated-access requirement ([Conventions and Definitions](#conventions)) is evaluated as delegated, so a token without `act` fails step 2 below.
* A token without `act` can serve a request that has no delegated-access requirement as a non-delegated request, even at a resource that advertises `actor_profile_required: true` ([Protected Resource Metadata](#protected-resource-metadata)).

When the RS evaluates a token as delegated, it MUST:

1. Validate the token and any presenter proof according to the token-specific rules below, and verify that the token issuer is trusted to convey the claims it carries, including, for a profile-conforming outermost actor, to assert its (`act.iss`, `act.sub`) pair, as step 2 of [Validate the Inbound Chain](#validate-inbound-chain) requires of an AS; for an actor object processed under local rules (step 2 below), local policy decides that trust.
2. Reject a token without `act`, and reject a visible chain exceeding the [depth limit](#validate-inbound-chain). If policy requires a complete chain, apply [Omitting Prior Actors](#omit-prior-actors). If policy limits total depth, apply the evidence rule in [Validate the Inbound Chain](#validate-inbound-chain). Where profile conformance is required ([Applicability](#applicability)), apply the recipient rules in [Actor Object Structure](#actor-object-structure) to every visible actor object, including the requirements for `iss` and `sub`; otherwise, the RS MAY process a nonconforming `act` under local rules, without inferring semantics for absent claims.
3. Identify the subject and the outermost actor. Reject the token if a profile-conforming outermost actor identifies the subject under [Profile Invariants](#profile-invariants). When local policy expects a token-specific identifier below to identify that actor, [Identifier Reconciliation](#identifier-reconciliation) applies.
4. For a profile-conforming outermost actor, apply [Actor Authorization](#actor-authorization).

The RS MUST NOT expose actor-specific rejection details beyond the error code outside its trust domain, including in `error_description`.

### JWT Access Token Processing {#jwt-access-token-rs-processing}

Client identifiers such as `client_id` and `azp` are inputs to the reconciliation check above and do not by themselves establish delegation ([Delegation Chains](#delegation-chains)).

The RS validates the token under {{Section 4 of RFC9068}} and `nbf`, when present, under {{RFC7519}}, and validates a top-level `cnf.jkt` binding under {{Section 7 of RFC9449}} or a `cnf.x5t#S256` binding under {{Section 3 of RFC8705}}. If the token carries no top-level `cnf` claim, the RS MUST treat the token as bearer even if the request contains a DPoP proof; a token whose `cnf` carries only a confirmation method that the RS does not support fails validation ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)).

The RS MUST respond to each failure that the following table lists as the table specifies.

| Failure | Response |
|---------|----------|
| Invalid token, missing actor information that this profile requires, a profile-conforming outermost actor that identifies the subject, an issuer not trusted for the outermost actor pair, unacceptable incomplete chain, a completed check that fails to establish required completeness or total depth under the applicable chain-validation rule, excessive depth, or certificate mismatch | HTTP 401, `invalid_token` |
| DPoP proof validation failure for a `cnf.jkt`-bound token | HTTP 401 per {{Section 7 of RFC9449}} |
| The token lacks the scope that the operation requires | HTTP 403, `insufficient_scope` ({{Section 3.1 of RFC6750}}) |
| When the token carries every scope that the operation requires, a reconciliation that processing requires to establish that two identifiers identify the same entity, which concludes without establishing it, or, when the subject also has the operation's authority, an actor check that concludes without establishing that the actor may exercise that authority for the subject, including when the RS does not accept the token's scope as evidence for that pair | HTTP 403, `actor_unauthorized`. The RS MUST NOT use `insufficient_scope` for actor-policy denial. |
| A temporary failure, such as an unavailable policy, mapping, or evidence service, that prevents identifier reconciliation, a completeness or total-depth check, or the subject or actor check from reaching a decision | A server error (HTTP 5xx), so that the client can retry |
{: title="Resource Server Error Responses"}

The RS uses the `Bearer` scheme ({{Section 3 of RFC6750}}) for bearer and mTLS-bound tokens ({{Section 3 of RFC8705}}) and the `DPoP` scheme ({{Section 7.1 of RFC9449}}) for DPoP-bound tokens; a resource that supports both and returns several challenges follows {{Section 7.2 of RFC9449}} to choose which one carries the error.

### Transaction Token Processing {#txn-token-rs-processing}

The RS validates a Transaction Token's signature, audience, temporal claims, and issuer under {{I-D.ietf-oauth-transaction-tokens}} and its deployment profile, identifying the issuer as [Transaction Token Claims](#transaction-tokens) specifies for `iss`.

The RS validates any top-level `cnf` using the deployment's proof mechanism ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)). The reconciliation check above applies when policy expects `req_wl`, which is supporting workload context only, to identify the current actor. The RS MUST reject through the deployment's Transaction Token rejection procedure, treating invalid tokens and proofs, and an outermost actor that identifies the subject, as validation failures, subject and actor-policy denials as authorization failures, and a temporary failure that prevents a decision as a server error.

## Actor Authorization {#actor-authorization}

A token carrying `sub` and `act` gives an RS two principals: the subject (`sub`), whose authorization is exercised, and the actor, identified by the outermost (`act.iss`, `act.sub`) pair, which makes the immediate request.  This section evaluates them as the (subject, actor) pair, for Transaction Tokens and JWT access tokens alike.

For every request that it accepts as delegated under this profile, the RS MUST establish both that the subject has authority for the operation and that the outermost actor, identified by its (`act.iss`, `act.sub`) pair, may exercise that authority for the subject; accepting a request as delegated under this profile requires a profile-conforming outermost actor, and an RS that accepts a token whose `act` lacks `iss` under local rules ([Validating Delegated Requests](#validating-delegated-requests)) does so outside this profile.  If either check fails or cannot be completed, the RS MUST reject the request: for a JWT access token, with the response that [JWT Access Token Processing](#jwt-access-token-rs-processing) gives for that failure, and, for a subject failure that it does not list, as it would for a non-delegated token; for a Transaction Token, as [Transaction Token Processing](#txn-token-rs-processing) specifies.

Under local policy, the RS can base the actor check on a registered delegation for the pair or on the actor's `sub_profile`.  It can rely on the token's `scope` for the actor check when it trusts the issuer to grant that scope for the subject and outermost actor together.

## Token Introspection {#token-introspection}

When token introspection ({{RFC7662}}) is used for delegated tokens, an AS MUST expose actor-profile information needed for equivalent RS processing.  For an active delegated token whose authorization context includes actor-profile claims, the introspection response contains the following members:

*  `active`: `true`, per {{Section 2.2 of RFC7662}}.
*  `sub`: REQUIRED.  The subject of the delegated token, as defined in {{RFC7662}}.
*  `act`: REQUIRED.  The actor object conforming to [Actor Object Structure](#actor-object-structure), including `act.sub`, `act.iss`, and any nested `act` chain, structured identically to the JWT form defined in this document.
*  `sub_profile`: REQUIRED when the token's authorization context includes a top-level `sub_profile`; otherwise OPTIONAL.
*  `scope`: REQUIRED.  The effective scope of the token.
*  `iss`: REQUIRED when the AS has a stable issuer identifier.
*  `chain_complete`: OPTIONAL.  `true` asserts that the returned chain is complete, and `false` that actors were omitted or filtered.  The AS MAY return `true` only when it has established that the token's chain was complete when issued and that the response includes every actor in that chain.  For example, the AS can establish completeness when it originates the chain or extends an inbound chain it has established as complete, and it includes every actor in the token it issues.  When it has not established that and the rules below do not require `false`, it MUST omit the member; the response then makes no claim about completeness, and an RS whose policy requires a complete chain establishes completeness as [Omitting Prior Actors](#omit-prior-actors) requires.

For a sender-constrained token, the AS MUST include the top-level `cnf` member in an active response, as {{Section 6.2 of RFC9449}} and {{Section 3.2 of RFC8705}} specify for DPoP and mTLS, and the RS validates the presenter against it as for a JWT access token ([JWT Access Token Processing](#jwt-access-token-rs-processing)).

The AS MUST return actor claims from the token's authorization context, including the nested chain as issued, except for the following privacy-filtering allowance.

If local privacy policy requires omitting inner actors, the AS MAY filter them but MUST include `"chain_complete": false`.  When it knows that the token's chain omits actors under [Omitting Prior Actors](#omit-prior-actors), it MUST include `"chain_complete": false` and the marking that the permitting profile or trust agreement defines, so that the RS can distinguish issuer omission from introspection filtering.

When `chain_complete` is `false`, the subject and the outermost actor remain available for authorization, and the RS records the incompleteness in any audit of the chain.  A `chain_complete` of `false` without an omission marking that the RS recognizes does not by itself require rejection under this profile.  An RS whose policy requires a complete chain rejects such a response, as [Omitting Prior Actors](#omit-prior-actors) requires, and an RS that enforces a total-depth limit applies the evidence rule in [Validate the Inbound Chain](#validate-inbound-chain).  An RS that does not require a complete chain and detects issuer omission through its marking processes the chain as the profile or trust agreement that permits omission defines ([Omitting Prior Actors](#omit-prior-actors)), and, if it enforces a total-depth limit, still applies that evidence rule.

Companion profiles with data aligned to `act` define their filtering behavior as required by [Companion Profiles and Extension Points](#companion-profile-extensibility).

An introspecting RS MUST apply the same processing ([Validating Delegated Requests](#validating-delegated-requests)) as for equivalent locally validated JWT claims, including [Actor Authorization](#actor-authorization).

If policy or token context indicates delegation, a missing `act` member is an inconsistency, and the RS MUST reject the token with HTTP 401 and `error="invalid_token"`; `actor_profile_required` alone does not indicate delegation.  Otherwise, the RS MAY treat an active response without `act` as non-delegated.

When revocation is integrated, the introspection response for a revoked delegated token returns `"active": false` per {{Section 2.2 of RFC7662}} and MUST NOT include the `act` or `sub_profile` members.

Short cache lifetimes for introspection responses about delegated tokens limit how long an RS keeps accepting a revoked token.

# Error Responses {#actor-profile-error-responses}

When an AS or TTS rejects a request for reasons related to actor-profile processing, it MUST use the error mappings in this section and construct the response per {{Section 5.2 of RFC6749}}.

Input-validation errors depend on the request's grant type.  On Token Exchange requests, including TTS requests, an invalid or policy-unacceptable `subject_token` or `actor_token` uses the `invalid_request` error code ({{Section 2.2.2 of RFC8693}}).  On JWT assertion grant requests, with the `jwt-bearer` or `jwt-dpop` grant type, an invalid assertion uses the `invalid_grant` error code ({{Section 3.1 of RFC7523}} and, for `jwt-dpop`, {{Section 5 of I-D.parecki-oauth-jwt-dpop-grant}}).  This distinction also applies to missing required claims, invalid actor structure, excessive inbound chain depth, and a failed identifier reconciliation that processing requires, except the [`may_act`](#may-act) match.  On Token Exchange, a rule that this document or the grant profile states with `invalid_grant` for a JWT assertion grant uses `invalid_request` instead.  On the authorization code and `refresh_token` grants, an input-validation failure under this profile, such as a valid proof whose key does not match its binding, uses `invalid_request`; `invalid_grant` remains for a code or refresh token that is invalid, expired, or revoked ({{Section 5.2 of RFC6749}}) and for a refresh token that its recorded delegation state makes unusable, including a recorded chain that fails a recheck ([Other Grants and Refresh Tokens](#delegated-token-issuance)).  On a grant type that a companion profile defines, it uses the error that profile gives or, when the profile gives none, `invalid_request`.

When an issuer cannot produce the output chain that [Determine the Output Chain](#determine-output-chain) requires, the error follows the cause.  An unusable input chain, including one whose outermost actor would identify the issued token's subject, is an input-validation failure: `invalid_request` on Token Exchange, including at a TTS, and `invalid_grant` on a JWT assertion grant; on the `refresh_token` grant, a recorded chain follows the rule below.  Valid inputs whose output cannot meet a resource's `actor_profile_required` use `invalid_target` ([Protected Resource Metadata](#protected-resource-metadata)).  On the `refresh_token` grant, a refresh token that its recorded delegation state makes unusable, including a recorded chain that the AS cannot carry into the refreshed token, uses the `invalid_grant` error code ({{Section 5.2 of RFC6749}}), as does a refresh that the AS refuses because a delegation on which the recorded grant depends has been revoked.  A temporary server failure, such as an unavailable issuance-state service, revocation service, or token store, is reported as a server error (HTTP 5xx) rather than with any of these codes, so that the client can retry rather than discard its grant.

If the issuer rejects a request because it cannot establish the proposed output key or certificate as the outermost actor's ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)), it uses the `invalid_request` error code on every grant type, even though the grant and any proof are valid.  An absent required proof follows the missing-proof rule below, and a valid proof that does not match an input's own binding is an input-validation failure.

When more than one check fails, these groups govern which error the AS or TTS returns, not the order in which it makes the checks.  Among errors in these groups, it returns one from the earliest group that applies:

1.  Client-authentication and proof-mechanism errors.
2.  The input-validation errors above, `invalid_grant` for a refresh token that its recorded delegation state makes unusable, and other `invalid_request` errors, including a rejection because the issuer cannot establish the proposed output key or certificate as the outermost actor's.
3.  `invalid_target`, `actor_unauthorized`, and `invalid_scope`, among which it can return any that applies.

Actor-authorization denials use the `actor_unauthorized` error code, an extension error permitted by {{Section 2.2.2 of RFC8693}}.

Proof failures use these error codes:

* **Invalid proof.**  A supplied invalid DPoP proof uses the `invalid_dpop_proof` error code, and a nonce challenge uses the `use_dpop_nonce` error code, per {{RFC9449, Sections 5 and 8}}.  Any other invalid required proof uses its mechanism's error code or, when the mechanism specifies none, the input-validation error for the request's grant type.
* **Valid proof with the wrong key.**  A valid proof whose key does not match the binding it must prove, such as a grant's `cnf.jkt` ([Verify Grant Binding and Prevent Replay](#grant-binding-replay)), is an input-validation failure.
* **Missing proof.**  Under the `jwt-dpop` grant type, a missing DPoP proof uses `invalid_dpop_proof`, or `use_dpop_nonce` when a nonce is required ({{Section 5 of I-D.parecki-oauth-jwt-dpop-grant}}), except that for an ID-JAG carrying `cnf`, this document follows {{Section 9.11.1.2.2 of I-D.ietf-oauth-identity-assertion-authz-grant}}, which specifies `invalid_grant`.  Any other missing required proof, including a grant proof, a workload-credential proof, or a presenter proof the deployment requires, uses the error its mechanism specifies for a missing proof or, when the mechanism specifies none, is an input-validation failure.

When a proof also authenticates the client, such as a WPT that authenticates the requester at a TTS ({{Section 11.5 of I-D.ietf-oauth-transaction-tokens}}), a missing or invalid proof is a client-authentication failure and uses `invalid_client` ({{Section 5.2 of RFC6749}}).

The following error codes apply to both AS and TTS endpoints:

| Error | Condition |
|-------|-----------|
| `invalid_request` | Malformed request, missing required request parameter, an actor addition that would exceed the depth limit or whose total depth the issuer cannot establish as within its limit, bearer continuation when sender-constrained output is required, or a rejection because the issuer cannot establish the proposed output key or certificate as the outermost actor's; on a Token Exchange, authorization code, or `refresh_token` request, or a companion-defined grant type whose profile gives no input-validation error, also input-validation failures under this profile |
| `invalid_grant` | On a JWT assertion grant request: input-validation failures, including an invalid assertion, untrusted issuer, or failed grant binding; on a `refresh_token` grant request: a refresh token that its recorded delegation state makes unusable, or a refresh that the AS refuses because a delegation on which the grant depends has been revoked |
| `invalid_scope` | No effective scope remains for reasons other than categorical actor denial, or a Transaction Token's scope authority cannot be determined |
| `actor_unauthorized` | Actor policy prohibits the request, rejects the actor type, or cannot confirm the required delegation relationship, except a `refresh_token` grant request that the AS refuses because a delegation on which the grant depends has been revoked |
| `invalid_target` | The AS cannot meet a resource's `actor_profile_required` ([Protected Resource Metadata](#protected-resource-metadata)), or, on a Token Exchange request, cannot issue for every requested `audience` and `resource` ([Common Issuance Rules](#common-issuance)) |
{: title="Error Codes for AS and TTS Requests"}

An `error_description` can describe which aspect of actor-profile processing failed, to the extent the server's security and privacy policy permits.

For a token-endpoint `actor_unauthorized` response, the client SHOULD check `entity_profiles_supported.actor` and any `error_description`.  A different actor credential or grant might resolve the failure; local-policy prohibitions might have no remediation.  After an RS returns this error, the client SHOULD obtain a token through a different actor credential or grant path.

The following is an example of an `actor_unauthorized` error response:

~~~json
{
  "error": "actor_unauthorized",
  "error_description": "Actor type not accepted for this scope"
}
~~~

# Metadata and Discovery {#metadata-and-discovery}

Authorization servers and resource servers advertise support for this profile using the following parameters:

| Parameter | Metadata | Capability |
|-----------|----------|------------|
| `authorization_grant_profiles_supported` | Authorization server | JWT authorization-grant profiles |
| `actor_profile_token_exchange` | Authorization server | Token Exchange input and output types |
| `entity_profiles_supported.actor` | Authorization server | Accepted actor entity types |
| `actor_profile_required` | Protected resource | Resource requirements for delegated requests |
{: title="Actor Profile Metadata Parameters"}

{{I-D.ietf-oauth-identity-assertion-authz-grant}} defines `authorization_grant_profiles_supported`, and {{I-D.mora-oauth-entity-profiles}} defines `entity_profiles_supported.actor`.  This document defines the remaining two parameters in [Authorization Server Metadata](#authorization-server-metadata) and [Protected Resource Metadata](#protected-resource-metadata).

These signals do not guarantee acceptance of a particular request or every combination of advertised capabilities, and they do not advertise authorization-code actor-selection mechanisms or per-scope or per-path actor type restrictions.  Deployments communicate such constraints through deployment documentation, agreements, or a companion profile.

## Authorization Server Metadata {#authorization-server-metadata}

This profile uses the following parameters in the AS metadata document ({{RFC8414}}):

`authorization_grant_profiles_supported`:
: OPTIONAL.  A JSON array defined by {{I-D.ietf-oauth-identity-assertion-authz-grant}}.  An AS that processes JWT authorization grants carrying actor-profile claims SHOULD include `urn:ietf:params:oauth:grant-profile:actor-profile`.  Including this value advertises the processing rules of [JWT Assertion Grants](#jwt-assertion-grants) on the paths where the AS applies this profile ([Applicability](#applicability)), not the grant types the AS accepts.  An AS advertising this value MUST also list in `grant_types_supported` each grant type it accepts for direct redemption of such grants: `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:jwt-dpop` ({{Section 5.2 of I-D.parecki-oauth-jwt-dpop-grant}}), or both.  An AS that also advertises the ID-JAG grant profile lists `urn:ietf:params:oauth:grant-type:jwt-bearer`, as {{Section 7.2 of I-D.ietf-oauth-identity-assertion-authz-grant}} requires.

`actor_profile_token_exchange`:
: OPTIONAL.  A JSON object advertising coarse Token Exchange capabilities for requests in which actor-profile processing can apply.  When this parameter is absent, the AS makes no claim about Token Exchange support under this profile.  This document defines the following members:

  *  `subject_token_types_supported`: OPTIONAL.  A JSON array of token-type URI strings indicating the `subject_token_type` values the AS accepts for Token Exchange requests in which actor-profile processing can apply.  Values that this document uses are:

     -  `urn:ietf:params:oauth:token-type:jwt`: JWT assertion grants ([JWT Assertion Grant](#jwt-assertion-grant-as-subject-token))
     -  `urn:ietf:params:oauth:token-type:id-jag`: ID-JAGs ({{I-D.ietf-oauth-identity-assertion-authz-grant}}), a JWT assertion grant profile ([JWT Assertion Grant](#jwt-assertion-grant-as-subject-token))
     -  `urn:ietf:params:oauth:token-type:access_token`: JWT access tokens ([JWT Access Token](#jwt-access-token-as-subject-token))
     -  `urn:ietf:params:oauth:token-type:id_token`: OpenID Connect ID Tokens ([OpenID Connect ID Token](#id-tokens))
     -  `urn:ietf:params:oauth:token-type:refresh_token`: refresh tokens ([Refresh Token](#refresh-tokens))
     -  `urn:ietf:params:oauth:token-type:txn_token`: Transaction Tokens ([Transaction Token](#txn-token-as-subject-token))

  *  `actor_token_types_supported`: OPTIONAL.  A JSON array of token-type URI strings indicating the `actor_token_type` values the AS accepts for Token Exchange requests in which actor-profile processing can apply.  Values that this document uses are:

     -  `urn:ietf:params:oauth:token-type:jwt`: JWT client assertions ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)) and workload identity credentials ([Workload Identity Credential](#workload-identity)), which [Validate the Actor Token](#actor-tokens) distinguishes
     -  `urn:ietf:params:oauth:token-type:access_token`: JWT access tokens ([JWT Access Token](#jwt-access-token-as-actor-token))

  *  `requested_token_types_supported`: OPTIONAL.  A JSON array of token-type URI strings indicating the `requested_token_type` values the AS accepts for Token Exchange requests in which actor-profile processing can apply.  Values that this document uses are:

     -  `urn:ietf:params:oauth:token-type:access_token`: JWT access tokens ([JWT Access Token Output](#jwt-access-token-propagation))
     -  `urn:ietf:params:oauth:token-type:jwt`: JWT assertion grants ([JWT Assertion Grant Output](#jwt-assertion-grant-issuance))
     -  `urn:ietf:params:oauth:token-type:id-jag`: ID-JAGs ({{I-D.ietf-oauth-identity-assertion-authz-grant}}), a JWT assertion grant profile ([JWT Assertion Grant Output](#jwt-assertion-grant-issuance))
     -  `urn:ietf:params:oauth:token-type:txn_token`: Transaction Tokens ([Transaction Token Claims](#transaction-tokens))

The following is an example of an AS metadata fragment:

~~~json
{
  "issuer": "https://as.enterprise.example",
  "token_endpoint": "https://as.enterprise.example/token",
  "grant_types_supported": [
    "urn:ietf:params:oauth:grant-type:token-exchange",
    "urn:ietf:params:oauth:grant-type:jwt-bearer"
  ],
  "dpop_signing_alg_values_supported": ["ES256", "RS256"],
  "authorization_grant_profiles_supported": [
    "urn:ietf:params:oauth:grant-profile:actor-profile"
  ],
  "actor_profile_token_exchange": {
    "subject_token_types_supported": [
      "urn:ietf:params:oauth:token-type:id_token",
      "urn:ietf:params:oauth:token-type:jwt",
      "urn:ietf:params:oauth:token-type:access_token",
      "urn:ietf:params:oauth:token-type:txn_token"
    ],
    "actor_token_types_supported": [
      "urn:ietf:params:oauth:token-type:jwt",
      "urn:ietf:params:oauth:token-type:access_token"
    ],
    "requested_token_types_supported": [
      "urn:ietf:params:oauth:token-type:id-jag",
      "urn:ietf:params:oauth:token-type:access_token",
      "urn:ietf:params:oauth:token-type:jwt"
    ]
  },
  "entity_profiles_supported": {
    "client": ["service", "ai_agent"],
    "subject": ["user", "service", "ai_agent"],
    "actor":   ["user", "service", "ai_agent"]
  }
}
~~~

## Protected Resource Metadata {#protected-resource-metadata}

This document defines the following parameter for use in Protected Resource Metadata ({{RFC9728}}):

`actor_profile_required`:
: OPTIONAL.  A boolean indicating that delegated access to the resource requires actor information conforming to this profile.  When the value is `false` or the parameter is absent, the metadata makes no such claim.  Non-delegated requests need not carry the `act` claim.

  An RS that expects delegated requests to carry actor-profile information SHOULD advertise `true`.  An RS can require actor-profile information without advertising `true`, but clients cannot then discover that requirement from metadata.

  A conforming token, or an explicitly documented introspection path that provides equivalent claims for opaque tokens, meets a `true` value.

  An AS that knows, by configuration or from this metadata, that `actor_profile_required` is `true` for the resource MUST reject a request that would produce a nonconforming delegated token for that resource with `invalid_target`, unless the token is an opaque access token for which a documented introspection path, not inferred from `actor_profile_required`, provides equivalent actor information ([Token Introspection](#token-introspection)).

  The parameter applies to the resource as a whole.  An RS with path-specific requirements MAY advertise `true` as a conservative resource-wide signal; metadata cannot express path-specific enforcement.

Clients discover the actor entity profile values that an AS accepts from the `entity_profiles_supported.actor` array in the metadata of the AS that issued or will issue their access token for the resource, normally one listed in the resource's `authorization_servers` array ({{RFC9728}}).

The following is an example of a Protected Resource Metadata fragment:

~~~json
{
  "resource": "https://api.travel-provider.example",
  "authorization_servers": [
    "https://as.travel-provider.example"
  ],
  "actor_profile_required": true
}
~~~

# Companion Profiles and Extension Points {#companion-profile-extensibility}

This document defines delegated identity as represented in the current token; companion profiles can define supplementary behavior such as provenance, transparency, or deployment-specific audit material.

A companion profile that builds on this profile:

*  MAY define additional top-level JWT claims, OAuth metadata parameters, or introspection response members that apply only to a token that conforms to this profile or to an introspection response for a delegated opaque access token under [Token Introspection](#token-introspection);
*  MAY define additional input types, grant types whose grants carry `act`, output types, sources of a new actor, or methods that establish a key or certificate as the actor's, and MUST specify for each:

   -  **Input type:** how an issuer unambiguously recognizes that the profile's credential validation profile applies to an input ({{Section 3.12 of RFC8725}}), including one whose token-type URI other credential types share; its validation, its issuer trust check or that it has none, and how it prevents replay or that it does not; for an input with a binding, whether a proof of that binding also asks for a sender-constrained output; and, for an `actor_token` type, how the issuer ensures that exactly one supported actor-credential profile applies ([Validate the Actor Token](#actor-tokens)).
   -  **`subject_token` type:** the items for an input type, its entries in [Subject Token Rules by Type](#subject-token-rules), and whether presenter rebind is prohibited, requires proof of the input's binding, or supersedes that binding; if rebind requires proof of both the input's binding and a different output key, how both proofs are conveyed and validated, or that the profile excludes that combination.
   -  **Grant type:** the items for an input type, its input-validation error code, and whether redemption carries the grant's chain and presenter forward or can establish a new actor.
   -  **Output type:** that its issuers apply [Common Issuance Rules](#common-issuance), where `act` and the presenter binding appear, how a recipient identifies the issuer of a token that carries `act`, and how a recipient validates that binding.
   -  **Source of a new actor:** the grant types or Token Exchange requests to which it applies, how it authenticates the actor and sets (`act.iss`, `act.sub`), and how it proves the new presenter.  The profile MUST NOT define a source that, at a TTS, makes a party the new actor because `may_act` names it.
   -  **Actor-key method:** the grant types or requests to which it applies, and how the issuer verifies that the key or certificate is the actor's ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)).
*  MUST preserve the meanings of the token's top-level `sub`, the outermost `act.sub`, the (`act.iss`, `act.sub`) actor identifier pair, the nested `act` chain ordering, and the top-level `cnf` claim for the current presenter;
*  MUST NOT reinterpret `act.iss`, nested `act` objects, or the top-level `cnf` claim as independently trusted prior-hop provenance artifacts;
*  SHOULD define any supplementary provenance, receipt, or chain-wide state in separate top-level claims or equivalent companion mechanisms rather than by overloading members inside inherited `act` objects;
*  if it defines data that aligns to the visible `act` chain, MUST specify the alignment rules, the behavior when coverage is partial, and the behavior when introspection or privacy filtering, or omission under [Omitting Prior Actors](#omit-prior-actors), suppresses part of the chain.

A companion profile can define authorization based on independently verifiable per-hop evidence that it carries in its own top-level claims, but not on nested `act` objects, which remain prior-actor context ([Validate the Inbound Chain](#validate-inbound-chain)).

An implementation that conforms only to this core profile MUST ignore unrecognized companion-profile claims, metadata parameters, and introspection response members unless another specification or local policy defines their meaning.  A deployment that requires support for a companion profile expresses that requirement through the companion profile's own metadata, through out-of-band agreement, or through another explicit local-policy mechanism.

# Deployment Considerations {#deployment-considerations}

[Validate the Inbound Chain](#validate-inbound-chain) requires trust in the token issuer's authority to assert the (`act.iss`, `act.sub`) pair.  Deployments establish that trust through federation metadata or trust-framework configuration for the `act.iss` context (for example, {{OpenID.Federation}}), pre-registration of the pairs or identifier forms that an issuer may assert, or bilateral or deployment-local policy rules that authorize the issuer to carry that class of actor identifier.

# Security Considerations

## Delegation Chain Integrity and Trust {#delegation-chain-integrity}

An attacker who can inject or forge `act` claims can impersonate an arbitrary actor and exercise a subject's permissions without authorization.  RS implementations validate the token signature and the issuer's trust before extracting actor claims ([Validating Delegated Requests](#validating-delegated-requests)).

Because inner `act` objects are set by upstream ASes and not re-signed at each hop, the integrity of the entire delegation chain depends on the signature of the token that carries it.  Short token lifetimes limit how long a compromised chain stays usable, and an expired token is rejected per {{Section 4.1.4 of RFC7519}} regardless of chain depth.

An AS that grants cross-domain actors the same rights as same-domain actors without an explicit trust decision extends the reach of a compromised upstream issuer.

## Self-Issued Authorization Grants {#security-self-issued-grants}

In a self-issued assertion grant, the acting entity is itself the grant's `iss` and directly asserts delegation to itself without any upstream AS having authenticated the actor or pre-validated the delegation relationship.  [Validate Delegation When an Actor Is Present](#grant-delegation) requires rejecting such grants by default; this section gives the controls a deployment needs when another specification or local policy enables them.

This section does not apply to client assertions used as `actor_token` ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)), for which `iss = sub = client_id` is the conformant pattern.

Because no upstream AS vouches for the actor's identity or the delegation relationship, the receiving AS MUST NOT treat the self-asserted delegation claim alone as a sufficient authorization basis.  When a deployment enables self-issued authorization grants, the receiving AS MUST at minimum:

*  Validate the JWT signature using the key identified in the JWT header, obtained from a pre-registered or otherwise independently trusted source for the self-issuing party.
*  Verify the `exp`, `iat`, and `nbf` claims per {{RFC7519}}.
*  To prevent replay, reject an assertion whose validated (`iss`, `jti`) pair has already been accepted ([Verify Grant Binding and Prevent Replay](#grant-binding-replay)), for as long as the assertion remains acceptable, including any allowed clock skew.
*  Apply the actor-profile validation and proof-of-possession requirements in [JWT Assertion Grants](#jwt-assertion-grants).
*  Establish the delegation relationship from an independent delegation basis such as a pre-registered grant, explicit consent record, or equivalent deployment-specific artifact.

In the absence of these controls, an attacker can self-assert an arbitrary (subject, actor) pair and bypass actor-profile authorization enforcement.  Deployments confine self-issued authorization grants to a single trust domain and do not propagate them across organizational boundaries.  Discovery of their acceptance is left to the enabling specification or local policy.

## Confused Deputy

A resource server that evaluates only `sub` when `act` is present is susceptible to a confused deputy attack: a malicious actor exploits a subject's pre-existing permissions without the subject's ongoing consent.  The mitigation is to authorize the (subject, actor) pair, as [Actor Authorization](#actor-authorization) describes.

## Actor-Authorization Bypass

A resource server that requires actor-profile information but does not apply [Actor Authorization](#actor-authorization) on every request path where it accepts delegated access, including introspection-based paths ([Token Introspection](#token-introspection)), lets an attacker bypass its actor policy.  Clients can overinterpret `actor_profile_required: true` when the request paths a deployment documents as requiring delegated access differ from those it enforces.

## Client Identity and Delegation {#client-identity-delegation}

* When `act` is present, implementations MUST NOT substitute `client_id`, `azp`, or another client-identity signal for it. A trusted mapping can identify the client and actor as the same entity.
* When several actors share a client registration, an actor credential that names each actor, such as a workload identity credential, gives each a distinct (`act.iss`, `act.sub`) pair; a JWT client assertion or the [`may_act`](#may-act) path names the shared client, so recipients cannot tell those actors apart.
* Issuers MUST NOT rewrite `client_id` or `azp` to represent delegation ([Common Issuance Rules](#common-issuance)).
* An AS MUST NOT waive an explicit-delegation requirement that applies to a request solely because the client uses a different grant type.  Where explicit delegation is required, an AS rejects a non-delegated exchange ([Determine the Presenter and Binding](#token-exchange-presenter-model)), and a resource rejects a token without `act` for a request subject to a delegated-access requirement ([Validating Delegated Requests](#validating-delegated-requests)).

## Entity Profile Trust {#subprofile-trust}

The token issuer asserts the `sub_profile` claim, so the claim is only as trustworthy as that issuer.  A resource server can configure the entity-type profiles it accepts per trust domain.

## Subject Namespace Translation {#subject-namespace-translation}

An AS or TTS can translate `sub` when crossing identifier namespaces only as [Common Issuance Rules](#common-issuance) permits.  Trust to perform that mapping is separate from trust to sign tokens.

A translated `sub` is authoritative only within the trust context of the issuer that performed the translation.  A recipient that relies only on the issued token can evaluate the translated `sub` as the subject in that issuer's namespace; equivalence to an upstream subject needs additional evidence, such as another specification, an identity-chain mechanism, or an explicit trust agreement.

## Presenter Binding {#presenter-binding}

Without top-level presenter proof of possession, any party can replay a leaked token.  A sender-constrained delegated token binds the current presenter (the outermost actor), and the RS validates the presenter proof against the top-level `cnf` claim ([Validating Delegated Requests](#validating-delegated-requests)).  Requesting delegated tokens with the `resource` parameter ({{RFC8707}}) also restricts their audience, which limits where a leaked token can be used.  Presenter rebind of a JWT access token or Transaction Token requires no proof from the prior presenter ([Determine the Presenter and Binding](#token-exchange-presenter-model)), so a requester holding a leaked bound JWT access token or Transaction Token can rebind it to a new actor that the requester itself establishes ([Delegation Chains](#delegation-chains)) and that is authorized to act for the token's subject.  The checks on the requester for a JWT access token or Transaction Token `subject_token` ([JWT Access Token](#jwt-access-token-as-subject-token), [Transaction Token](#txn-token-as-subject-token)) limit this to requesters that local policy permits to exchange such tokens, but neither check shows that the prior presenter agreed to the handoff.

This document does not define per-hop actor-key provenance within the delegation chain.  Deployments that need stronger assurance for prior-hop provenance use an additional mechanism outside the scope of this document, such as signed hop receipts, transparency-log-based recording, or another future extension; [Actor Object Structure](#actor-object-structure) prohibits interpreting `act.iss` as a hop-provenance marker.

## Delegation Depth Limits

The [depth limit](#validate-inbound-chain) bounds parsing work. If an omission marking conveys a count of omitted actors, that count can understate total depth when introspection filters additional actors.

Extensions that attach per-hop signed material grow token size in proportion to chain depth.  Combined with the depth of 4 or more that [Validate the Inbound Chain](#validate-inbound-chain) recommends for cross-domain multi-hop implementations, such mechanisms can exceed transport limits (HTTP header limits are often 8 KB); token introspection ({{RFC7662}}) avoids carrying them inline.

## Actor Identity Rotation {#actor-identity-rotation}

A key-derived `act.sub`, such as a JWK thumbprint, changes the actor identity on every key rotation.  Delegation grants and policy bindings that reference an actor identifier do not transfer when `act.sub` changes, for example because an agent instance is replaced or an identifier namespace migrates, so deployments re-establish them; tokens issued under the old identifier remain valid until they expire.

## Delegation Revocation {#delegation-revocation}

Token revocation ({{RFC7009}}) does not by itself revoke a delegation relationship or propagate revocation to downstream tokens.  Without an additional revocation mechanism, those tokens can remain usable until expiration; short lifetimes, combined with introspection at sensitive resources, limit that delay.

An AS with authoritative knowledge that a delegation has been revoked SHOULD refuse to issue a token that relies on that delegation, including on continuation or refresh.  Revocation of a prior hop is enforced through the AS's own issuance records or independently verifiable evidence, not through nested `act` objects.  When AS policy requires a revocation check for a delegation, the AS MUST perform that check regardless of the delegation's position in the inbound chain.  A required check that the AS cannot complete leaves the relationship unconfirmed ([Determine the Output Chain](#determine-output-chain)); a temporary failure is a server error ([Error Responses](#actor-profile-error-responses)).

Long-lived refresh behavior can delay revalidation of upstream delegation; refresh-token policy, delegation-state storage, and cross-hop revocation remain deployment-specific.

# Privacy Considerations {#privacy}

Delegation chains can reveal sensitive information about user behavior, enterprise topology, software suppliers, and internal tool composition.  An issuer controls that disclosure where it makes the choice: which audiences receive a delegated token, and which optional members, such as `act.sub_profile` and extension members, it puts in an actor object it creates.  Issuers SHOULD include in an actor object they create only the optional actor information that the token's recipients need, bearing in mind that a recipient requiring an actor type rejects a token without one ([Actor Object Structure](#actor-object-structure)).  Inherited actor objects are copied intact ([Determine the Output Chain](#determine-output-chain)); an issuer whose local privacy requirements would require omitting one rejects the request rather than truncating the chain, unless omission is permitted ([Omitting Prior Actors](#omit-prior-actors)).  Introspection can filter inner actors for a particular recipient, marking the response with `chain_complete: false` ([Token Introspection](#token-introspection)).

Pairwise subject identifiers can reduce correlation across relying parties.  Keeping an identifier stable and never reassigning it prevents a later entity from inheriting an earlier entity's identity.

The same logical entity can appear in different identifier namespaces, such as `azp`, `req_wl`, and `act.sub`; [Identifier Reconciliation](#identifier-reconciliation) relates them only through configured mapping rules, not string equality.

A Transaction Token's `txn` value links service calls in the same transaction and can enable correlation across organizations.  {{Section 15 of I-D.ietf-oauth-transaction-tokens}} gives privacy guidance for Transaction Token claims and logging.

The `act.sub_profile` claim reveals the actor's entity type, including whether it is an AI agent.  In some jurisdictions or deployment contexts, this disclosure can be legally significant or can reveal sensitive information about user behavior and tool composition.

The `req_wl` claim, which every Transaction Token carries ({{Section 9.2 of I-D.ietf-oauth-transaction-tokens}}), can reveal internal workload topology.  A Transaction Token is accepted only within the trust domain that its `aud` identifies ({{Section 9.2 of I-D.ietf-oauth-transaction-tokens}}), and an AS does not carry `req_wl` into a JWT access token ([Transaction Token](#txn-token-as-subject-token)).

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
*  Description: Boolean indicating whether the `act` delegation chain in the introspection response is complete.  When `false`, one or more inner `act` chain entries have been omitted during token issuance at this or an earlier hop, or during introspection filtering.
*  Change Controller: IETF
*  Reference: [Token Introspection](#token-introspection) of this document

--- back

# Cross-Domain Delegation Example {#appendix-cross-domain}

Alice authorizes a travel assistant to book a trip. The enterprise AS issues an ID-JAG naming the assistant as actor. The assistant redeems it at the travel provider for an access token. When the booking tool exchanges that token for a Transaction Token, the TTS authenticates the tool, authorizes it to act for Alice, and adds it as the outermost actor.

The examples show only the members relevant to this profile and omit others, such as `exp`, `iat`, and the Transaction Token context claims.  Request parameters are shown one per line without URL encoding, and long lines are wrapped as {{RFC8792}} specifies.  AgentJKT and ToolJKT, as in [the Introduction's table](#illustrative-use-case), name the assistant's and the booking tool's keys; `cnf.jkt` carries their thumbprints.  The `examples` directory of the [draft's repository](https://github.com/mcguinness/draft-mcguinness-oauth-actor-profile) has a fuller variant of this flow, a metadata preflight, and a service-to-service example with a human subject.

| Party | Identifier |
|-------|------------|
| Alice | `https://idp.enterprise.example/users/alice` |
| Enterprise AS | `https://as.enterprise.example` |
| Travel assistant | `https://agents.enterprise.example/travel-assistant` |
| Travel provider AS | `https://as.travel-provider.example` |
| TTS | `https://tts.travel-provider.example` |
| Booking tool | `https://tools.travel-provider.example/booking-tool` |
{: title="Parties in the Cross-Domain Example"}

## ID-JAG from the Enterprise AS {#example-id-jag}

The assistant presents Alice's ID Token as `subject_token`.  Its client assertion serves as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)), and its DPoP proof shows the key (AgentJKT) that the ID-JAG will bind:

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

The enterprise AS confirms that Alice permits the assistant to act for her ([Determine the Output Chain](#determine-output-chain)) and issues an ID-JAG that names the assistant as actor and is bound to AgentJKT:

~~~json
{
  "iss": "https://as.enterprise.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "sub_profile": "user",
  "aud": "https://as.travel-provider.example",
  "resource": "https://api.travel-provider.example",
  "client_id": "travel-assistant-client-id",
  "jti": "a1b2c3d4-...",
  "scope": "booking:create",
  "cnf": { "jkt": "NzbLsXh8uDCcd7MN..." },
  "act": {
    "sub": "https://agents.enterprise.example/travel-assistant",
    "iss": "https://as.enterprise.example",
    "sub_profile": "ai_agent"
  }
}
~~~

`client_id` names the assistant's client registration at the travel provider, which ID-JAG requires.  `act.sub` is the `sub` of the assistant's client assertion, its `client_id` at the enterprise AS, and `act.iss` is the enterprise AS ([Validate the Actor Token](#actor-tokens)).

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

Under [JWT Assertion Grants](#jwt-assertion-grants), the travel provider AS validates the ID-JAG and its `jti`, verifies that it trusts the enterprise AS to assert this delegation and the assistant's (`act.iss`, `act.sub`) pair, and verifies the DPoP proof against `cnf.jkt`.  It carries the chain unchanged into an access token that is still bound to AgentJKT:

~~~json
{
  "iss": "https://as.travel-provider.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "sub_profile": "user",
  "aud": "https://api.travel-provider.example",
  "client_id": "travel-assistant-client-id",
  "jti": "xyz987",
  "scope": "booking:create",
  "cnf": { "jkt": "NzbLsXh8uDCcd7MN..." },
  "act": {
    "sub": "https://agents.enterprise.example/travel-assistant",
    "iss": "https://as.enterprise.example",
    "sub_profile": "ai_agent"
  }
}
~~~

The assistant calls the booking tool's API with this token and a DPoP proof for AgentJKT.  The booking tool validates both and authorizes Alice and the assistant as the (subject, actor) pair ([Actor Authorization](#actor-authorization)).

## Transaction Token from the TTS {#example-txn-token}

The booking tool cannot present the access token to the inventory service, because that token is bound to AgentJKT.  It exchanges the token at the TTS, presenting its WIMSE workload identity credential ({{I-D.ietf-wimse-workload-creds}}) as `actor_token` and, with the same value, in the `Workload-Identity-Token` header, and a Workload Proof Token for its own key (ToolJKT) in the `Authorization` header with the `WPT` scheme, whose `wth` claim matches that credential and whose `oth` claim covers the access token under a `subject_token` member that this deployment's profile defines ({{Section 2 of I-D.ietf-wimse-wpt}}).  That specification defines no use at a token endpoint; this deployment's profile does, and uses the WPT to authenticate the requester, one of the methods that {{Section 11.5 of I-D.ietf-oauth-transaction-tokens}} lists:

~~~
POST /token HTTP/1.1
Host: tts.travel-provider.example
Content-Type: application/x-www-form-urlencoded
Authorization: WPT <WPT for ToolJKT>
Workload-Identity-Token: <booking tool's workload identity credential>

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<access token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<booking tool's workload identity credential>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&requested_token_type=urn:ietf:params:oauth:token-type:txn_token
&audience=https://travel-provider.example
&scope=inventory:check
~~~

This is a presenter rebind ([Determine the Presenter and Binding](#token-exchange-presenter-model)).  The TTS validates the credential and proof, confirms that the booking tool may act for Alice, adds the tool as the outermost actor over the inbound chain, and, as this deployment's profile specifies, binds the Transaction Token to ToolJKT, the key in the credential's `cnf.jwk`.  This deployment authorizes an inventory check as part of creating a booking, so `inventory:check` stays within the authority of the access token's `booking:create` ([TTS Request Processing](#transaction-token-output-rules)):

~~~json
{
  "iss": "https://tts.travel-provider.example",
  "sub": "https://idp.enterprise.example/users/alice",
  "sub_profile": "user",
  "aud": "https://travel-provider.example",
  "txn": "550e8400-e29b-41d4-a716-446655440000",
  "scope": "inventory:check",
  "req_wl": "https://tools.travel-provider.example/booking-tool",
  "cnf": { "jkt": "0ZcOCORZNYy9ZhHiZN..." },
  "act": {
    "sub": "https://tools.travel-provider.example/booking-tool",
    "iss": "https://tools.travel-provider.example",
    "sub_profile": "service",
    "act": {
      "sub": "https://agents.enterprise.example/travel-assistant",
      "iss": "https://as.enterprise.example",
      "sub_profile": "ai_agent"
    }
  }
}
~~~

The outermost `act.iss` is the namespace context for the tool's identifier, here the Workload Identifier Origin of the tool's workload identifier ([Validate the Actor Token](#actor-tokens)).  The inventory service authorizes Alice and the booking tool; the assistant is prior-actor context, kept for audit ([Validate the Inbound Chain](#validate-inbound-chain)).

# Service-to-Service Delegation Example {#appendix-service-to-service}

A billing job runs as a workload, and a report worker acts for it.  Both the subject and the actor are workloads, and the resource authorizes them as a pair.  As in [Cross-Domain Delegation Example](#appendix-cross-domain), only the relevant members are shown.

| Party | Identifier |
|-------|------------|
| Billing job (subject) | `https://workloads.example.com/billing-job` |
| Report worker (actor) | `https://workloads.example.com/report-worker` |
| AS | `https://as.example.com` |
| Reports API | `https://reports.example.com` |
{: title="Parties in the Service-to-Service Example"}

The billing job hands its access token for the Reports API to the report worker.  The worker exchanges it at the AS, presenting its client assertion as both `client_assertion` and `actor_token` ([JWT Client Assertion](#jwt-client-assertion-as-actor-token)), and a DPoP proof for its key, WorkerJKT.  In this presenter rebind, the AS confirms that local policy lets the worker exchange tokens addressed to the Reports API ([JWT Access Token](#jwt-access-token-as-subject-token)) and act for the billing job ([Determine the Output Chain](#determine-output-chain)), and issues:

~~~json
{
  "iss": "https://as.example.com",
  "sub": "https://workloads.example.com/billing-job",
  "sub_profile": "service",
  "aud": "https://reports.example.com",
  "client_id": "https://workloads.example.com/report-worker",
  "jti": "k7m2p9",
  "scope": "reports:generate",
  "cnf": { "jkt": "q3Vb8NrT0xLw5kYh2PcZ..." },
  "act": {
    "sub": "https://workloads.example.com/report-worker",
    "iss": "https://as.example.com",
    "sub_profile": "service"
  }
}
~~~

`act.sub` is the client assertion's `sub`, and `act.iss` is the AS at which the worker is registered ([Validate the Actor Token](#actor-tokens)).  The Reports API validates the token and the DPoP proof for WorkerJKT, then makes both checks of [Actor Authorization](#actor-authorization): the billing job holds `reports:generate`, and local policy lets the report worker exercise it for the billing job.  If that policy names only the billing job, a token in which the same worker acts for another job fails the actor check, and the Reports API rejects it with `actor_unauthorized`, although the worker's own credentials are valid.

Local policy authorizes the report worker to run a long report job that can outlast the billing job's access token, so the AS also returns a refresh token ({{Section 2.2.1 of RFC8693}}) and records the `act` chain for the grant ([Other Grants and Refresh Tokens](#delegated-token-issuance)).  The worker is a confidential client, so the refresh token is bound to that client, not to WorkerJKT ({{Section 5 of RFC9449}}).  To refresh, the worker authenticates with a new client assertion and presents a new DPoP proof for WorkerJKT:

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

Client authentication establishes that the requester is the recorded outermost actor, and the DPoP proof shows that it holds WorkerJKT, so the AS can bind the refreshed token to that key ([Sender Constraint and Proof-of-Possession Validation](#delegated-pop-validation)).  The AS carries the recorded chain into the refreshed token; only token-specific claims, such as `jti`, change:

~~~json
{
  "iss": "https://as.example.com",
  "sub": "https://workloads.example.com/billing-job",
  "sub_profile": "service",
  "aud": "https://reports.example.com",
  "client_id": "https://workloads.example.com/report-worker",
  "jti": "q4t8v1",
  "scope": "reports:generate",
  "cnf": { "jkt": "q3Vb8NrT0xLw5kYh2PcZ..." },
  "act": {
    "sub": "https://workloads.example.com/report-worker",
    "iss": "https://as.example.com",
    "sub_profile": "service"
  }
}
~~~

The refreshed `act` claim has the same parsed JSON value as the recorded chain, as [Other Grants and Refresh Tokens](#delegated-token-issuance) requires, so a comparison of the two ignores member order and whitespace.  If the AS can no longer recover the recorded chain, for example because the grant still identifies a recorded chain but the chain record it references is confirmed lost, it rejects the refresh rather than issue a token without `act`; a temporary failure to read that record is a server error instead ([Error Responses](#actor-profile-error-responses)):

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

* Gave bound and bearer continuation precedence over the `may_act` path and specified `invalid_request` for bearer continuation when sender-constrained output is required.
* Bounded ID Token exchange scope by the subject's authority, made a JWT access token's `client_id` the requesting client, stated where a new actor's `sub_profile` comes from, and let a client-derived actor identify its client.
* Made the resource server's error rows disjoint, gave a missing-`iss` input chain, an incomplete revocation check, and a failed recheck of a recorded refresh chain their outcomes, and rejected a request that needs two DPoP keys.
* Removed requirements that restated a dependency or repeated another rule in this document, made requirements with no observable outcome and most operational and Security Considerations requirements descriptive, and removed permissions that granted nothing.
* Applied the JWT assertion grant, Token Exchange, and TTS procedures only where Applicability requires the profile or the issuer's configuration selects it; other requests follow their own grant and token specifications.
* Made the actor that an independent delegation basis identifies outside Token Exchange a new actor for the output chain, rejected a new actor that is the subject, and required issuers and resource servers to reject a profile-conforming inbound chain whose outermost actor identifies the subject, and required issuers to reject a carried outermost actor that would identify the issued token's subject.
* Required an implemented credential validation profile before an inbound `act` is processed, gave assertion grants a recognition rule and a `subject_token_type`, applied ID-JAG's redemption rules to an ID-JAG `subject_token`, and rejected an ID Token that carries `act`.
* Required an actor identifier based on a `client_id` to be unique across tenants, allowing a tenant-specific `act.iss`, prohibited deriving an actor pair that equals the token's own (`iss`, `sub`) for a different entity, derived a WIMSE actor's `act.sub` from its normalized identifier and `act.iss` from that identifier's Workload Identifier Origin, and required a WPT's `wth` to cover a workload-credential `actor_token`.
* Stated once that a delegated token is bound only to a key or certificate established as the outermost actor's, listed the evidence, including a key-bound authorization code and a key that an authenticated client proves in the same request, and rejected with `invalid_request` a request whose required binding cannot be met; a bearer access token is permitted otherwise, and an output whose `token_type` is `N_A` that cannot be bound to a proposed key is issued unbound only where its specification permits.
* Gave each `subject_token` type's rebind behavior, keeping a refresh token's sender constraint on rebind.
* Required an AS to reject a non-delegated exchange that policy requires to be delegated, whatever the grant type, and to apply a policy-required revocation check at any position in the inbound chain; an AS that knows a delegation is revoked refuses tokens that rely on it, including on continuation and refresh.
* Gave error codes for an output chain the issuer cannot produce, an unusable refresh token or one refused for a revoked delegation, a public client on the `may_act` path, and a declined ID-JAG resource on Token Exchange; mapped ID-JAG's redemption errors to `invalid_request` on Token Exchange, missing and mismatched proofs to the grant type's input-validation error, and a failed proof that authenticates the client to `invalid_client`.
* Prohibited rejecting a client assertion sent as both `client_assertion` and `actor_token` as a replay of itself, limited the `actor_profile_required` introspection exception to opaque access tokens, and deferred to {{Section 7.2 of RFC9449}} when a resource returns several challenges.
* Widened the companion-profile extension points to input, grant, and output types, sources of a new actor, and methods that establish an actor's key.
* Defined Deployment Profile and Omission Marking, imported Trust Domain from Transaction Tokens, and folded or removed terms that another section or {{RFC8693}} already defines; folded Capability Signaling Usage into the Metadata introduction, and removed the rule that singled out `txn_token` in `actor_profile_token_exchange`, and the Identity Chaining metadata advice.
* Extended resource server issuer trust to the outermost actor pair, barred an issuer or recipient configured for nested chains from rejecting visible depth 2 for its visible-depth limit alone, and made the resource server's (subject, actor) check a MUST for every request accepted as delegated under this profile, with the error code given by the decision that failed.
* Stated that the preserve-or-reject default does not establish that a chain is complete: a recipient that requires a complete chain rejects one unless a trusted positive assertion or an agreement covering the chain as delivered establishes completeness, a total-depth limit needs positive evidence for an inbound chain and for the chain an issuer produces by adding a hop, an AS returns `chain_complete: true` only after establishing completeness, and an absent `chain_complete` no longer means complete.
* Defined an unchanged chain, including a refreshed one, as an equal parsed JSON value, added a refresh to the service-to-service example, and updated the examples to WIMSE WPT -02 and a WIMSE actor's Workload Identifier Origin as `act.iss`.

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
* Aligned Transaction Token rules with {{I-D.ietf-oauth-transaction-tokens}}: `act` only for delegation, `sub` unchanged on replacement, scope within the `subject_token`'s authority, and presenter proof and rejection per the deployment profile.
* Used `may_act.iss` as the identifier context when present, and preserved inherited actor objects, their extension and confirmation members, and unrecognized `sub_profile` values unchanged.
* Resource servers validate mTLS-bound tokens, require `iss` on every visible actor object when conformance is required, identify the outermost actor by its (`act.iss`, `act.sub`) pair, treat a missing `act` in introspection as an error only when delegation is indicated, and enforce the depth limit.
* Clarified actor-token classification and validation for standalone JWT client assertions, JWT access tokens, and WIMSE workload credentials, including each type's `act.iss` and a client check for a bearer JWT access token.
* Tightened the metadata triggers and added the ID-JAG token type to `requested_token_types_supported`.
* Removed BCP 14 keywords from guidance no other party can observe, made RFC 6749, RFC 7800, OpenID Connect Core, and ID-JAG normative, corrected citations, and aligned the examples on one travel scenario.

-00

* Initial version.
