# Agenda

### 10:05 - 10:15 Imagine Recap with Soumya

- Survey response rate excellent, results and analysis coming up!

### 10:15 - 10:20 Category Page Hooks with Tommy

- Replacing Redux slowly over time

- This time, pagination goes into local state handled by Hooks

- GraphQL queries as well

- **Have most of the hooks we're writing migrated to Peregrine?**  
_The idea is that we write functional components and see what patterns emerge_

### 10:20 - 10:25 Configuration Management with James

- In [#1224](https://github.com/magento-research/pwa-studio/pull/1244) we created a centralized configuration management system based on env vars

- We are migrating Buildpack tools to use it

- Use it in the "top layer" or initial script to push configuration into your system

- **Does this address [#1247](https://github.com/magento-research/pwa-studio/pull/1247), where variables are not properly encoded into Webpack builds?**  
_Probably not, since it does not change which files Webpack transpiles; it probably needs to transpile node_modules as well_

### 10:25 - 10:30 Layered Navigation and Facet GraphQL

- [#797](https://github.com/magento-research/pwa-studio/pull/797) is in need of a maintainer and advocate

- Layered navigation is in high demand, so it would be a great contribution and raise your profile to help out

- GraphQL team has asked for PWA contributors' help in improving the `filters` types

- Open your GraphQL Playground to mess around with the filters in `product` queries

### Open Floor

- Jordan shared his mobile app based on PWA Studio