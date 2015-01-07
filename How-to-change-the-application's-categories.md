Clacks-Ohana-Search can search and display all or a subset of services listed on the API. 

The categories available to the search interface are primarily controlled by two environment variables namely, PREREQUISITE_CATEGORY and CATEGORIES. These are both set in `config/application.yml` for the various environments.

**Prerequisite Category**

`PREREQUISITE_CATEGORY`: is the name of the category that all services appearing on the app must be associated with. If you want all services to be made available to the application then you can leave this variable blank. 

**Category Filters**

`CATEGORIES`: is the list of categories available as a filter on the application. This should be in the form of a comma separated string without spaces e.g. 'Childcare,Clubs,Sport,Support,Health,Learning,Prenatal & Babies,Music & Drama'.

The homepage uses this list to generate a list of buttons, this is marked up in the homepage template: [app/views/welcome/index.html.erb](https://github.com/digitalWestie/clacks-ohana-search/blob/master/app/views/welcome/index.html.erb). Lines 22 ~ 26 should look something like: 

```ruby 
<% for category in CATEGORIES %>
  <li class="col-md-6 col-sm-6">
    <%= link_to category, services_path("category[]" => category), class: "button #{category.parameterize}" %>
  </li>
<% end %> 
```

This will generate a list item and link to the search page with the category parameter. The link's class attribute will be set to a parametrized version (downcased and spaces stripped) of the category name. The resulting `.button.category-name` class is then used to style the button more specifically, possibly adding an icon to the button. Note the above embedded ruby could easily be replaced with bespoke markup, just so long as the path with the category parameter follows the same pattern.

The generated markup looks a bit like this:

```html
<li class="col-md-6 col-sm-6">
  <a class="button prenatal-babies" href="/services?category%5B%5D=Prenatal+%26+Babies">Prenatal &amp; Babies</a>
</li>
```

In this case the link has a `.prenatal-babies` css class set in the [clacksStyles stylesheet](https://github.com/digitalWestie/clacks-ohana-search/blob/master/app/assets/stylesheets/clacksStyles.scss.erb).