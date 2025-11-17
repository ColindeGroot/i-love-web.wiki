# CSS Scroll Buttons

I had some new idea's for my blog site. One of them being a carousel with gitrepo's. For this the CSS ::scroll-button is a perfect way to to display items without the need of any JS (if you don't really care about full accessibility)

Scroll buttons in CSS are a (somewhat) new feature and are not supported by all browsers meaning you will have to use JS as backup :(

For the carousel I made a scroll container in which I will add the buttons.

``` CSS

/* scroll container */
.git-showcase{
    width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

/*items inside the container*/
.git-repos {
  width: 100%;
  overflow: auto;
  display: flex;
  gap: 1em;
  list-style: none;
  scroll-behavior: smooth;
  anchor-name: --repocarousel;
  scroll-snap-type:x mandatory;
  scroll-marker-group: after;
}
```

The buttons are positioned using anchor positioning (Also not fully supported) since using positioning with absolute doesn't work as well on the scroll buttons.

I used scroll behavior to make the scroll smoother and more predictable.

``` CSS
.git-repos::scroll-button(left),
.git-repos::scroll-button(right) {
  content: "<";
  border: none;
  background-color: #3ee577;
  font-size: 3rem;
  height: 60px;
  width: 60px;
  border-radius: 50%;
  cursor: pointer;
  position: fixed;
  position-area: left center;
  position-anchor: --repocarousel;

  translate: -50%;
}

.git-repos::scroll-button(right) {
  content: ">";
  position-area: right center;
  translate: 50%;
}
```
The buttons are pseudo elements which you can view in the inspector tools:

<img width="410" height="42" alt="image" src="https://github.com/user-attachments/assets/32b98e2c-0340-4246-8be9-eae380b9a428" />


