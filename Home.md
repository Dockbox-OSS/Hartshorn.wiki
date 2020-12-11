## About
Selene is a platform agnostic plugin/extension framework providing advanced utilities to develop against a variety of Minecraft plugin platforms.

## Motivation
Often plugin platforms for Minecraft are either very low level, causing plugin developers to have to implement the same thing over and over again. Or too high-level, lacking the ability for developers to easily perform complex actions.

Above all that, all platforms have their own unique API, meaning each plugin has to uphold "Write often, implement often", meaning they have to rewrite and implement their plugin for each platform they wish to support. Selene aims to change that mindset to "Write once, implement often", meaning plugins have to be written only once, and Selene is responsible for the lower implementation.

Selene does this by acting as a middleware framework on top of these platforms. By moving as much logic as possible towards a platform agnostic framework plugins, or as they are called within Selene 'extensions', only have to be implemented using Selene's API. Additionally Selene aims to do as much as possible 'in-house', meaning that core functionality such as the [Command API](https://github.com/GuusLieben/Selene/wiki/Commands) only require a small portion of logic to be implemented by the platform. Some functionality is even completely isolated from the platform, meaning no future implementations are required, like the [Event API](https://github.com/GuusLieben/Selene/wiki/Events).

## Approach
Unlike most plugin platforms and frameworks, Selene aims to provide extensibility to as many places as possible, rather than separating logic. This is why Selene doesn't use 'plugins', but instead uses 'extensions'. Within Selene, each extension is able to provide as much functionality as a developer may need.

Additionally, it is not required to implement classes for commonly used types which require metadata. Since [JSR175](https://jcp.org/en/jsr/detail?id=175) Java frameworks and applications have been using increasingly more annotation-based metadata over previous solutions like XML. Selene follows this trend by focusing on a clear annotation based solution.