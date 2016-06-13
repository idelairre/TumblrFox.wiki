## Mixins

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
