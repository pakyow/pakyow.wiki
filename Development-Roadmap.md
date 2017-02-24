This is the public roadmap for Pakyow development. Everything that the core team has decided to include in the framework will be listed here. You can participate in early discussions on the [#code channel in the forums](http://forums.pakyow.org/c/code). Consider this a living document that will evolve as we work towards the next release.

# Next Release: 1.0

We're currently hard at work on the official 1.0 release. Get excited! 🐧

_Note that we'll be dropping support for all but the latest Ruby release (so probably >= 2.4)._

## Release Goals

**1. Pakyow should offer the best out of the box experience for people new to web dev.**

We aren't trying to build a better version of Framework X. Instead, we focus on solving new and interesting problems that nobody else is thinking about. In doing so, we create a unique experience and offer a simple way to build new types of web apps. It's also important for us to optimize for bringing new users into web development. We'll do this in a few ways:

- Have the best user-facing docs possible.
- Improve error messages to include possible steps to take for resolution.
- Make it ridiculously easy to get from new project to working feature.

**2. Pakyow's codebase should be well-architected, well-tested, and well-documented.**

Features are often implemented as experiments that evolve quite a bit from their original implementation. We've learned a lot through this process, but it's also led to a good amount of technical debt. We want revisit the implementation of current features and apply what we've learned. Here are some more specific aspects to this effort:

- Cleanup and simplify the architecture of core features.
- Write comprehensive inline documentation for the public api.
- Create proper unit / integration tests, written in a consistent manner.
- Create feature tests for core features that demonstrate the end-user experience.

**3. Pakyow should be the most performant framework available for Ruby.**

Our approach to routing and views makes the framework quite performant in comparison to alternate approaches. Properly implemented, performance should only improve with regards to response times as well as memory usage. We are less interested in squeezing out every ounce of performance and more interested in just making the framework do less work. If possible, we'd like to hit the following metrics (bearing in mind that metrics depend a lot context and don't mean that much):

- Boot a moderately sized application in less than 250ms.
- Respond to a request in less than 1ms, including db access and view render.
- Reduce the memory footprint to less than 50MB per process.

## Refactors & Changes

- ~~Rack 2.0 Support~~
- Clearer Terminology  
[discussion](http://forums.pakyow.org/t/clearer-terminology-for-1-0/97) | Related Issues: [#162](https://github.com/pakyow/pakyow/issues/162), [#212](https://github.com/pakyow/pakyow/issues/212), [#213](https://github.com/pakyow/pakyow/issues/213), [#214](https://github.com/pakyow/pakyow/issues/214)
- Multiple App Instances Per Process (Environment)  
[discussion](http://forums.pakyow.org/t/multiple-app-instances-per-process-environment/98) | WIP PR: [#210](https://github.com/pakyow/pakyow/pull/210)
- Consistent App State Definition  
[discussion](http://forums.pakyow.org/t/multiple-app-instances-per-process-environment/98) | WIP PR: [#210](https://github.com/pakyow/pakyow/pull/210)
- Freeze After Booting  
[discussion](http://forums.pakyow.org/t/multiple-app-instances-per-process-environment/98) | WIP PR: [#210](https://github.com/pakyow/pakyow/pull/210)
- Intelligent Process Reloading  
[discussion](http://forums.pakyow.org/t/intelligent-process-reloading/115) | Related Issues: [#219](https://github.com/pakyow/pakyow/issues/219)
- Improved Code Loading & Organization  
[discussion](http://forums.pakyow.org/t/v1-0-code-loading-organization/116) | Related Issues: [#220](https://github.com/pakyow/pakyow/issues/220), [#221](https://github.com/pakyow/pakyow/issues/221), [#222](https://github.com/pakyow/pakyow/issues/222), [#223](https://github.com/pakyow/pakyow/issues/223), [#224](https://github.com/pakyow/pakyow/issues/224)
- Router Improvements  
[discussion](http://forums.pakyow.org/t/v1-0-router-improvements/117) | WIP PR: [#211](https://github.com/pakyow/pakyow/pull/211)
- Shared Partials  
[discussion](http://forums.pakyow.org/t/v1-0-shared-partials/121) | Related Issues: [#225](https://github.com/pakyow/pakyow/issues/225), [#226](https://github.com/pakyow/pakyow/issues/226)
- WebSocket Delivery Guarantees
- Better Dependency Exclusion  
[discussion](http://forums.pakyow.org/t/pakyow-library-exclusion/43/9) | Related Issues: [#145](https://github.com/pakyow/pakyow/issues/145)
- Ring.js Tests / Docs
- Pakyow CSS Release / Docs
- Presenter Optimizations
  - StringDoc as Evalation
  - Parity Between Attrs / UIAttrs
  - Replace ViewComposer
- Improved Error Messages

## New Features

- Data Layer
- Reflection
- Asset Pipeline
- Backend View Objects
- Feature Organization
- Internationalization
- View Query Language
- Security By Default
- Plugin Support
- Themes
- Emoji / Icons 🤓
- View Formatters
- Better Form Setup
  - nested resources
- Scoped View Versions
- Worker Helpers
- WebSocket File Uploads