# Overview

This document identifies a set of primary application metrics for the Venia reference PWA storefront and the methodology used to collect them.

# The Primary Metrics

* [First Contentful Paint](https://developers.google.com/web/tools/lighthouse/audits/first-contentful-paint?utm_source=lighthouse&utm_medium=unknown)
* [First Meaningful Paint](https://developers.google.com/web/tools/lighthouse/audits/first-meaningful-paint?utm_source=lighthouse&utm_medium=unknown)
* [Speed Index](https://developers.google.com/web/tools/lighthouse/audits/speed-index?utm_source=lighthouse&utm_medium=unknown)
* [First CPU Idle](https://developers.google.com/web/tools/lighthouse/audits/first-cpu-idle?utm_source=lighthouse&utm_medium=unknown)
* [Time to Interactive](https://developers.google.com/web/tools/lighthouse/audits/time-to-interactive?utm_medium=unknown&utm_source=lighthouse)
* [Max Potential First Input Delay](https://developers.google.com/web/updates/2018/05/first-input-delay?utm_source=lighthouse&utm_medium=unknown)
* Time to First Byte

# How to Measure

## Production Artifact

The public demo site for the Venia reference PWA storefront is located at https://venia.magento.com.

:memo: Currently we only measure the home page. Soon we will add additional pages such as Category, PDP and additional flows such as Checkout.

### Lighthouse

A [Lighthouse Audit](https://developers.google.com/web/tools/lighthouse/#devtools) provides measurements for the following primary metrics:

* First Contentful Paint
* First Meaningful Paint
* Speed Index
* First CPU Idle
* Time to Interactive
* Max Potential First Input Delay

#### How to run a Lighthouse Audit

1. Navigate to https://venia.magento.com
1. Open the Chrome Developer Tools
1. Open the `Audits` tab
1. Select the following options:

| Option | Value |
| --- | --- |
| Device | Mobile |
| Audits | All of them |
| Throttling | Simulated Slow 4G, 4x CPU Slowdown |
| Clear Storage | Yes |

5. Run the audit

##### Audit Results

The metrics are reported like so:

![Screen Shot 2019-09-19 at 9 38 13 AM](https://user-images.githubusercontent.com/13182778/65254028-3c7ed880-dac1-11e9-9a05-ab8544c76c0a.png)

### WebPageTest

A [WebPageTest audit](https://webpagetest.org/) provides measurements for the following primary metrics:

* Time to First Byte

#### How to run a WebPageTest Audit

1. Navigate to https://www.webpagetest.org/
1. Select the following options:

| Option | Value |
| --- | --- |
| Website URL | https://venia.magento.com |
| Test Location | Moto G (gen 4)
| Browser | Moto G4 - Chrome

3. Click `Start Test`

##### Audit Results

The metrics are reported like so:

![Screen Shot 2019-09-18 at 9 44 10 AM](https://user-images.githubusercontent.com/13182778/65258979-823f9f00-dac9-11e9-91a2-bd1b0d60b73d.png)

## Development

We could profile our React application and its components in production but best practices are to perform this profiling in development to better highlight areas for improvement.

Here are [the official React docs](https://reactjs.org/docs/optimizing-performance.html#profiling-components-with-the-chrome-performance-tab).

There aren't any associated primary metrics with a React Performance Profile, but it does help us identify where our rendering bottlenecks are.

We follow [this tutorial](https://calibreapp.com/blog/react-performance-profiling-optimization/) to identify potentially troublesome components.