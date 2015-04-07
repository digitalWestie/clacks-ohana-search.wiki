## How styles are handled in Rails apps like Clacks Ohana Search

As in most Rails 4 apps, you can find the javascripts, images, and stylesheets in the `app/assets/` folder. In the stylesheets folder you'll notice most of the files have [SASS](http://sass-lang.com/guide) `.scss` extensions. SASS provides some handy features to organise CSS such as partials, variables, nesting etc. You don't need to use the SCSS / SASS syntax if you don't want to, you can still write regular CSS into those files.

In order for this additional functionality to work, the assets have to be pre-compiled. Pre-compiling also minifies and fingerprints assets. This is all handled by Rails' asset pipeline which you can [read more about here](http://guides.rubyonrails.org/asset_pipeline.html). So that the precompiler knows which files to precompile, `application.js` and `application.css` act as manifest files.

In both the javascript and stylesheets folders you'll notice some files have the `.erb` extension in addition to `.scss` or `.js`. This means that they can have embedded ruby in them, allowing us to output variables. In this case the embedded ruby is being used to define the location of image assets and/or output variables from the configuration files. 

### Image locations

Since rails fingerprints images, the name of the file will change. Consequently you will need to use rails' asset path helper to point your stylesheets to image files. 

For example, the below refers to the background image found in `clacks-ohana-search/app/assets/images/ck-background-mobile.png` -

```
body {
  background: url('<%= asset_path('ck-background-mobile.png') %>') top center #77a441 no-repeat;
...
```


## Workflow of altering styles

1. Find the appropriate style and delete/alter it
2. Save the file
3. Remove pre-compiled assets `rake assets:clobber`
4. Re-compile the assets `rake assets:precompile RAILS_ENV=production`
5. Refresh (and clear cache) on browser to view changes
