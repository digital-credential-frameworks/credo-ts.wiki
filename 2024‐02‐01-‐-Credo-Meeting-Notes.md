# 2024-02-01 Credo Contributors Meeting Notes
    
Link to meeting recording: <LINK>
    
## Attendees
    
- Ariel Gentile - 2060 (a@2060.io)
- Kim Ebert - Indicio (kim@indicio.tech)
- Timo Glastra - Animo (timo@animo.id)
- Sai Ranjit Tummalapalli - AyanWorks (sairanjit.tummalapalli@ayanworks.com)
- Jorge Flores - Entidad (jorge@entidad.io)
    
## Resources
    
- Open Wallet Foundation Discord: https://discord.gg/openwalletfoundation (#credo)
- Agent JavaScript Docs: https://aries.js.org/
- Repositories:
    - Credo: https://github.com/openwallet-foundation/credo-ts
    - Credo Extensions: https://github.com/openwallet-foundation/credo-ts-ext
    - Aries Mobile Agent React Native: https://github.com/hyperledger/aries-mobile-agent-react-native
    
## Status Updates
    
- Aries Bifold
    - Discussion about moving to OWF. Voted positive
- Aries WG
    - Moving Accepted protocols to Adopted and some of them to retired


## Agenda
    
- 0.5.0 recap and remaining tasks to get our first official @credo-ts release published in NPM
- Credo examples repo by @Timo Glastra and @Sai Ranjit . Minimal examples that shows how to use different features.
- Issue with !use_frameworks

 
## Meeting notes

- Credo 0.5.0 release
    Relevant features since v0.4.2:
    - Issue revocable AnonCreds credentials (https://github.com/openwallet-foundation/credo-ts/pull/1427)
    - did:peer:2 and did:peer:4 support in DID Exchange (https://github.com/openwallet-foundation/credo-ts/pull/1550)
    - DIF Presentation Exchange over DIDComm (Aries RFC 510) support (https://github.com/openwallet-foundation/credo-ts/pull/1676)
    - DID Rotation/Hang-up support (https://github.com/openwallet-foundation/credo-ts/pull/1699)
    - DID Caching (https://github.com/openwallet-foundation/credo-ts/pull/1710)
    - Message Pickup V2 Live Mode (https://github.com/openwallet-foundation/credo-ts/pull/1638)
    - OpenID4VC and SD-JWT-VC support (https://github.com/openwallet-foundation/credo-ts/pull/1708)

  Remaining tasks:
    - Test 0.5.0 release in mobile wallet
    - Stable release for shared components
    - Cache improvements for Indy AnonCreds objects and Indy VDR
    - Announcement blog post
        - And a workshop in April
    - Announcing new version and rename on as much channels as possible
- Story behind the logo
    - Not really a story, but some thought went into it yes. The cut out hole in within the C looks a bit like a lightbulb if you look at it sideways. This felt like a good association because it wan't too literal, but I do feel that a framework that supports SSI solutions is something that feels new/innovative and the more we move forward in time, more ideas/lightbulb moments will come forward form this. Not only with literal solutions, but just the way we look at the technologies we have available and how we choose to use them. I also chose to make three little blobs outside of the letter, to slightly (very loosely) refer to the triangle of trust. I also wanted a combination of something that felt modern (gradient/color choice/roundness of the design) together with something hard/sharp (the way the "blob" exists the C).
    - Also credentials are little pieces of information of ourselves that we choose to extend to others in order to get stuff done. So I really liked how these little blobs feel like pieces of information leaving the letter C, but still somehow connected to it.
    - It's an abstract logo so there is a lot of things you can associate with it, but these are a few of what came to mind when I was making this one ^