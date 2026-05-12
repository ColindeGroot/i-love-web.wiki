# Sibling-count and sibling-index
A while back CSS introduced a cool feature allow us to use sibling-count and sibling-index. While this is not baseline yet it does get supported by over 75 precent of browsers:


Sibling count allows for much easier calculations that needed a lot of CSS or even JS in order to work. I made a slider using sibling count for an easy background animation delay. Using sibling count in this example I delay the animation for every present sibling making it look like they have different animations:

<img width="1360" height="549" alt="Screenshot 2026-05-11 at 16 14 33" src="https://github.com/user-attachments/assets/c5914ed1-9611-4e8d-b170-fe3c8be67438" />


## Exercise
To see how the index works 
```css

article {
    background-size: calc(250% + sibling-index() * 20%)calc(250% + sibling-index() * 20%);
    animation: moveBg linear infinite alternate;
    animation-duration: calc(15s + sibling-index() * 1.5s);


```

For each sibling the background gets larger and the animation takes longer making them look like different animations. Whilst not that impressive in this case it can be used for really cool scenario's. Seeing you can easily control the styling now I think this is a very powerfull selector for layouts as well


