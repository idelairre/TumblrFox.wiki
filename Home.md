# TumblrFox Wiki

## About

This documentation is mostly for myself and anyone interested in seeing what is hanging around the Tumblr window object. It would not make sense to outright steal Tumblr's code since it is very minified/uglified and hard to read but it can provide inspiration for developing pure Backbone apps that are not dependent on frameworks such as Marionette or Thorax.

## Component fetching

TumblrFox includes a component fetcher (namespaced as `Tumblr.Fox.Utils.ComponentFetcher`) which basically jacks into the webpackJsonp window object, turns every module function into a string and searches through them for key words in the minified code. Its horrendously ugly but it works and manages to keep up with successive Tumblr updates where using `require` on the module number you want is not guaranteed to always work on a rapidly changing code-base.

## Expanding Tumblr components for the greater good

## Tumblr Backbone view

Below is an example of a typical TumblrFox component that expands Tumblr's proprietary Backbone view. Two things are noticeable immediately that seperate this from normal Backbone views:

* There is a `subviews` hash which includes variables and dependencies to pass to child components
* There are extra life cycle methods like `afterSubviewsRender()` (similiar to Marionette's life cycle methods)
* There is an array of mixins

Tumblr's Backbone.View is actually a very self-aware, modular and extensible class that is at least functionally on par with view-layer component's like React's. Behind the scenes a number of things happen "automagically," for instance, Tumblr views manage the teardown process and wrap the `initialize()` block with code that emits events, verifies that everything has rendered and sets flags to indicate that everything has completed. There are also methods, although its hard to divine their use via minified code, which manage and render view items by creating "container views." Tumblr has clearly solved a lot of problems with dependencies and encapsulation in their Backbone app.

    const SearchComponent = TumblrView.extend({
        className: 'filter-search',
        template: TemplateCache.get('searchFilterTemplate'),
        mixins: [ChromeMixin, LoaderMixin],
        subviews: {
          filters: {
            constructor: get('FiltersComponent'),
            options: opts => {
              return {
                model: opts.model,
                state: opts.state,
                searchOptions: opts.searchOptions,
                FiltersDropDown: get('FiltersDropDownComponent')
              }
            }
          },
          input: {
            constructor: get('InputComponent'),
            options: opts => {
              return {
                model: opts.model,
                conversations: opts.conversations,
                state: opts.state,
                searchOptions: opts.searchOptions
              }
            }
          },
        //...
        },
        initialize(options) {
          assign(this, pick(options, ['blog', 'conversations', 'searchOptions', 'state']));
          this.model = new BlogSearch({
            blogname: Tumblr.Prima.currentUser().id,
            themeParams: this.blog.get('global_theme_params')
          });
          this.posts = new PostsModel({
            blogSearch: this.model
          });
        },
        render() {
          this.$el.html(this.template);
          this.bindEvents();
        },
        afterRenderSubviews() {
          this.$userList = this.searchResultView.$el;
          this.$filters = this.filters.$el;
          this.$settings = this.settings.$el;
          this.$input = this.input.$el;
          this.$input.find('input').attr('data-js-textinput', '');
          this.input.model.set(this.options); // this enables the nsfw filter
          this.set('showUserList', false);
        },
        ///...
    });

Tumblr has made it so that everything that is available to the container view can be returned to subviews inside the subview hash by wrapping variables in a function/return clause, which is very handy if you don't like deconstructing global objects.

## Tumblr View life-cycle methods

Tumblr views include several useful life-cycle methods which implicitly call numerous private helper functions to manage the views teardown and initialization process.

### `beforeRender()`

Called before the main render function. Calls `noop` if undeclared.

### `afterRender()`

Implicitly called after the view has been rendered. Triggers a `rendered` event, sets the `rendered` property to true and then verifies that subviews have been rendered.

### `render()`

Wraps the default Backbone initialize function with `beforeRender()` and `afterRender()`.

### `afterRenderSubviews()`

Called after `afterRender()` and after subviews have been verified to be initialized and rendered correctly.

### `beforeRemove()`

Called right after subviews have been removed.

### `afterRemove()`

Called after the view has been removed. Traverses all Backbone view properties (e.g. `$el`, `attributes`, and so on) and deletes them. Declares the view disposed by setting a `disposed` property to true and sets `rendered` to false.

## Tumblr container components

## Tumblr mixins

Tumblr mixins function just like React mixins used to: you declare them in an array before your initialization block and they pass methods and properties into your view.

Below is an example mixin that appends Tumblr's "Knight Rider" rainbow loader bar to a drop down component (I would have called it the "Pride Loader" myself):

    const LoaderBar = new Mixin({
        toggleLoading(loading) {
          if (!this.loader) {
            this.loader = new Loader({
               $container: this.$el,
               type: 'bar',
               classModifiers: 'top',
               loading: true
           });
          }
          this.loader.set('loading', loading);
        }
      });

     //...

      const PrideComponent = TumblrView.extend({
         className: 'pride',
         template: $('#prideTemplate').html(),
         mixins: [LoaderMixin]

     //...

The Tumblr view will automagically apply the mixin to to your component and `toggleLoading()` will be available for your viewing pleasure.
