9## Tumblr container

This is a bizarre component that shares a number of attributes with the default Backbone model. Even though it doesn't require a template or view element it defines a "default selector": `[prima-component="${componentName}"]` which allows it to be queried, presumably this is if it is assigned a `rootEl`. It also has "container" and "data" as properties with getters and setters. Data seems to be fetched from a directory or url-like string, e.g., `get('Components/Peepr')` and then passed into sub-components. This component is typically used to manage popovers, such as activity and notification popovers bound to Tumblr's nav icons. It has a large list of useful methods for automagically managing popover css attributes such as its position and classes.

The initialization hash options are managed by a higher hierarchically but "dumb" view (such as an icon or tab view) and passed into the container component _via_ by setting a `viewOptions` property in the containers initialization hash.

    const TumblrPopoverContainer = TumblrContainer.extend({
        name: 'TumblrPopover',
        view(e) {
          assign(e, {
            pinnedTarget: $('#tumbr_button'),
            isFixedPosition: true,
            autoTeardown: false,
            teardownOnEscape: false
          });
          return new TumblrPopoverComponent(e);
        },
        show() {
          this.view.show();
        },
        render() {
          this.view.render();
          this.trigger('append');
        }
      });

    //... elsewhere...
    
    const FilterIcon = TumblrView.extend({
        template: $('#iconTemplate').html(),
        className: 'tab iconic tag_stuff',
        id: 'stuff_button',
        events: {
          'click button': 'togglePopover'
        },
        initialize(options) {
         this.options = assign({}, options);
       },
       render() {
         this.$el.html(this.template);
         $('.tab_bar').append(this.$el);
         this.popover = new TumblrPopoverContainer({
           viewOptions: {
             state: this.options.state,
           }
         });
       },
       togglePopover() {
         if (!this.options.rendered) {
           this.popover.render();
           this.options.rendered = true;
           return;
         }
         this.popover.show();
       }
     });