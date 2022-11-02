# Additional Skeleton components

## Vertical Menu
![imagen](https://user-images.githubusercontent.com/113903151/199608387-55ea5397-fc17-496a-96bd-11d2410f73e7.png)

```
<div class="scroller mainContainer row">
        <nav  class="verticalMenu columns b-two projectListContainer">
            <ul class="projectList">
                <li class="project">Project 1</li>
                <li class="current project">Project 2</li>
                <li class="project">Project 3</li>
                <li class="project">Project 4</li>
            </ul>
            <div id="prueba" class="addProject icons"><i class="fa fa-plus-circle"></i></div>
        </nav>
</div>
```

### SASS
```
@mixin verticalMenu($theme, $generalColors) {
    nav.verticalMenu {
        height: 100%;
        background-color: map.get($theme, "accentLight");
        color: map.get($generalColors, "fontColorLight");
        ul li {
            padding: 2.5rem 4rem;
            &:hover {
                background-color: map.get($theme, "accentDark");
            }
        }
        .addProject {
            padding: 2.5rem 4rem;
            font-size: 2rem;
        }
    }
}
```

***
## Horizontal Menu
![imagen](https://user-images.githubusercontent.com/113903151/199608459-8541ac28-be80-43bd-9898-53c9f9b063d2.png)

 ```
<nav class="horizontalMenu row">
<div  class="columns b-eleven s-ten projectListContainer">
  <ul class="projectList">
    <li class="project">Project 1</li>
    <li class="current project">Project 2</li>
    <li class="project">Project 3</li>
    <li class="project">Project 4</li>
  </ul>
</div>      
<div class="column columns b-one s-two addProject"><i class="fa fa-plus-circle"></i></div>
</nav>
```

### SASS
```
@mixin horizontalMenu($theme, $generalColors) {
    nav.horizontalMenu {
        background-color: map.get($theme, "accentLight");
        line-height: 0;
        color: map.get($generalColors, "fontColorLight");

        i {
            font-size: 2rem;
            padding: 1em 0;
        }

        .projectListContainer {
            height: 100%;
            padding: 0 2rem 0 2rem;

            ul.projectList {
                display: flow-root;
                margin: 0;

                li {
                    padding: 1.2em 1.5em;
                    border: map.get($theme, "accentDark") 2px solid;
                    background-color: map.get($theme, "accentDark");
                    margin: 1rem .5rem 0 0;
                    border-radius: 10px;
                    float: left;
                    list-style: none;
                    cursor: pointer;
                    color: map.get($generalColors, "fontColorLight");
                    &.current {
                        color: map.get($generalColors, "fontColorMedium");
                        border-color: map.get($theme, "primary");
                        background-color: map.get($theme, "primary");
                   }
                   &:hover {
                       background-color: map.get($theme, "accentLight");
                   }
                }
            }
        }
    }
}
```

***
## Dropdown Menu

***
## Tabs Menu
![imagen](https://user-images.githubusercontent.com/113903151/199608056-e003e94c-e42b-4184-a17b-bed122645ef6.png)

***
## Accordion Menu
![imagen](https://user-images.githubusercontent.com/113903151/199607979-9f47ef26-7aa9-48ae-98bf-99b15a64650b.png)



