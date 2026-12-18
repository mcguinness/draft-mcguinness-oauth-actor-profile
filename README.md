<!-- regenerate: off (set to off if you edit this file) -->

# OAuth Actor Profile for Delegation

This is the working area for the IETF [OAUTH Working Group](https://datatracker.ietf.org/group/oauth/documents/) Internet-Draft, "OAuth Actor Profile for Delegation".

The draft profiles the OAuth 2.0 Token Exchange `act` claim so that authorization servers and resource servers in different trust domains represent and validate delegated actors consistently.  The working group adopted it from draft-mcguinness-oauth-actor-profile-02.

* [Editor's Copy](https://oauth-wg.github.io/draft-ietf-oauth-actor-profile/#go.draft-ietf-oauth-actor-profile.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-ietf-oauth-actor-profile)
* [Working Group Draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-actor-profile)
* [Compare Editor's Copy to Working Group Draft](https://oauth-wg.github.io/draft-ietf-oauth-actor-profile/#go.draft-ietf-oauth-actor-profile.diff)

## Proposed Changes for -01

The `proposed-01` branch holds the changes proposed for the next revision, for working group review as a pull request against `main`.  Its commits are a sequence reconstructed and ordered for that review, not the revisions in which the text was written.  Most of them each make the change described by one Document History entry.

* [Editor's Copy with the Proposed Changes](https://oauth-wg.github.io/draft-ietf-oauth-actor-profile/proposed-01/draft-ietf-oauth-actor-profile.html)

## Examples

The [examples](examples/) directory has a fuller version of the cross-domain flow, with a metadata preflight, and a service-to-service example with a human subject.

## Related Drafts

The individual drafts on actor receipts, actor proofs and authority bounds, and the proposals that build on them, were kept here before adoption.  They now have their own repositories:

* [draft-mcguinness-oauth-actor-receipts](https://github.com/mcguinness/draft-mcguinness-oauth-actor-receipts)
* [draft-mcguinness-oauth-actor-proofs](https://github.com/mcguinness/draft-mcguinness-oauth-actor-proofs)
* [draft-mcguinness-oauth-actor-authority-bounds](https://github.com/mcguinness/draft-mcguinness-oauth-actor-authority-bounds)

## Contributing

See the
[guidelines for contributions](https://github.com/oauth-wg/draft-ietf-oauth-actor-profile/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).
