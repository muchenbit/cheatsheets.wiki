### Features:
For each section of our app, we typically have at least 3 views -- Index, Create, Edit.

To be able to keep a consistent file structure please name them consistently like this:
* FeatureIndex.js
* EditFeature.js
* CreateFeature.js

~~~
src/
    views/
        Feature/
            - FeatureIndex.js
            - CreateFeature.js
            - EditFeature.js
~~~~

For other additions, please use your discretion and let me know so I can add it to the wiki.


### Components
When developing your features, you may need to abstract components to keep file size down and maintainable. This is totally cool and rad so just add those components under a relevant directory in `src/components/`. (ie: `src/components/Feature`) If the component you're creating is reusable, add it to a relevant directory (ie: Form or UI)