This wiki page contains Theia developer onboarding training.

This programme assumes the reader is familiar with the following:
- [javascript](https://developer.microsoft.com/en-gb/javascript/) programming (level: basic/competent)
- [node.js](https://nodejs.org/en/learn) javascript environment (level: basic/competent)
- [object-orientated](https://en.wikipedia.org/wiki/Object-oriented_programming) programming principles (level: basic/competent)

# Introduction

Overview/big-picture:
- Blog: [What is Eclipse Theia?](https://eclipsesource.com/blogs/2018/06/20/welcome-at-eclipse-theia/) (9min read)
- Video: (2019) [Eclipse Theia and Che, explained and explored!](https://www.youtube.com/watch?v=oVjAknEtlLQ) (37min)
- Website: [Cloud.EMF]() project website - note the [Coffee Editor Example](https://eclipse.dev/emfcloud/#coffeeeditoroverview)
- Video: (2023) [Future Modelling Tools with Eclipse Theia](https://www.youtube.com/watch?v=LbMzt0OxOic) (26min)

Specific tooling:
- [Langium language tooling](https://langium.org/)
- [Eclipse GLSP](https://eclipse.dev/glsp/) overview and [documentation](https://eclipse.dev/glsp/documentation/)

# Using React with Javascript

The [experiment/smalcolm/react-getting-started](https://github.com/metadatadriven/typescript-101/tree/experiment/smalcolm/react-getting-started) branch contains code and documentation based on the [Learn React in 30 minutes](https://www.youtube.com/watch?v=hQAHSlTtcmY) video.

To follow-along and develop your own code takes approx 3 hours.

Useful reference documentation:
- [Getting Started](https://react.dev/learn) official React docs
- List of [Absolutely Awesome React Components](https://github.com/brillout/awesome-react-components)

# Introduction to Typescript

The [experiment/smalcolm/monorepo](https://github.com/metadatadriven/typescript-101/tree/experiment/smalcolm/monorepo) branch contains code and documentation in the README that follows along with the [How to build your first Typescript project](https://www.youtube.com/watch?v=jBmrduvKl5w) video (30min)

Another useful video is [React Typescript Tutorial for Beginners](https://www.youtube.com/watch?v=xTVQZ46wc28) although it uses the [vite](https://vitejs.dev/) bundler not [yarn](https://yarnpkg.com/) which we will need.

Theia is setup as a monorepo using yarn ad lerna. If this is not familiar then read [this blog post](https://www.honeybadger.io/blog/monorepo-yarn-workspace-lerna/) which was used in the [experiment/smalcolm/monorepo](https://github.com/metadatadriven/typescript-101/tree/experiment/smalcolm/monorepo) branch.

References:
- [The (official) Typescript handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Yarn package manager](https://yarnpkg.com/)
- [Lerna monorepo tool](https://lerna.js.org/)

# Dependency injection using InjectifyJS

First watch these YouTube videos:
- [Dependency Inversion Principle Explained](https://www.youtube.com/watch?v=9oHY5TllWaU) (12:59)
- [Dependency Injection in Typescript](https://www.youtube.com/watch?v=PB3pbXsdLdc&list=PLkyPUqu7ThxYMATLWT2R5iLOj7jCOtHBH) (16:04)

Then read the following article:
- [How to inversify() in Eclipse Theia](https://eclipsesource.com/blogs/2018/11/28/how-to-inversify-in-eclipse-theia/) (10min read)
