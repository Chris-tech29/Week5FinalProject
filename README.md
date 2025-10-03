# Week 5 Final Project (Arsenal website)

## Custom CSS I Had to Write
```css
@keyframes bounce {
    0%, 20%, 50%, 80%, 100% {
        transform: translateY(0);
    }
    40% {
        transform: translateY(-5px);
    }
    60% {
        transform: translateY(-2px);
    }
}
```
Since i wanted a simple bounce animation that was subtle and not distraacting i just made my own since bootstrap doesnt have a bounce animation

## Hardest Component: Carousel
The carousel was really hard because because i had a lot of trouble making everything the same size and making it fill the viewport all evenly, i figured out that using the calc() came in super useful to still leave a tiny bit of whitespace so the user knows to scroll 

## Easiest Component: Tabs
The tabs were super easy because of bootstrap tabs working eithout making my own css i just had to add the colors and there was also no problems with making it responsive on mobile
## How Bootstrap Helped Me
Bootstrap made Responsive design way easier since i didnt have to make media queries for everything by just using the bootstrap grid system. Tinme saved on components like the navbar, tabs, and accordion came in super handy with my time management especially since i decided to do this project last minute again.