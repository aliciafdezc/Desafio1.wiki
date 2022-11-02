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
            padding: 2em 1.5em;
        }

        .projectListContainer {
            height: 100%;
            padding: 0 2rem 0 2rem;

            ul.projectList {
                display: flow-root;
                margin: 0;

                li {
                    float: left;
                    list-style: none;
                    cursor: pointer;
                    color: map.get($generalColors, "fontColorLight");
                    &.current {
                        background-color: map.get($theme, "primary");
                    }
        
                    &:hover {
                        background-color: map.get($theme, "accentDark");
                    }
                }
            }
        }
    }
```


***
## Accordion Menu
![imagen](https://user-images.githubusercontent.com/113903151/199607979-9f47ef26-7aa9-48ae-98bf-99b15a64650b.png)

```
<ul class="settingsMenu">
   <li><i class="fa fa-caret-down"></i>Menu</li>
   <div>
      <article class="style"><i class="fa fa-bars"></i>Change position</article>
   </div>
   <li class="collaborators"><i class="fa fa-caret-down"></i>Collaborators</li>
   <div>
      <article><i class="fa fa-user-plus"></i>Add collaborators</article>
      <article><i class="fa fa-users"></i>Requests</article>
   </div>
   <li class="privacy"><i class="fa fa-caret-down"></i>Stats</li>
   <div>
      <article><i class="fa fa-area-chart"></i>Area chart</article>
      <article><i class="fa fa-bar-chart"></i>Bar chart</article>
      <article><i class="fa fa-pie-chart"></i>Pie chart</article>
   </div>
</ul>
```

### SASS
```
.settingsMenu {
   width: max-content;
   padding: 1rem 0 1rem 0;
   z-index: 20;
   border-radius: 10px;
   background-color: map.get($theme, "tertiary");
   transition: .1s .2s;
   display: block;
   visibility: hidden;
   position: absolute;
   top: 4.2rem;
   right: -3rem;
   margin: 0;
   font-size: 1.4rem;
   box-shadow: 2px 2px 10px map.get($theme, "accentLight");

   li {
      background-color: map.get($theme, "secondary");
      padding: 1.5rem 2.5rem;
      cursor: pointer;
      border-bottom: 1px map.get($theme, "primary") solid;

      &:hover {
          background-color: map.get($theme, "tertiary");
          border-color: map.get($theme, "tertiary");
          color: map.get($generalColors, "fontColorLight");
          font-weight: bold;

           i { color: map.get($generalColors, "fontColorLight"); }
     }

     &:last-of-type { border-bottom: none;}

     i { color: map.get($generalColors, "fontColorDark"); }
  }

  div {
     display: none;
     background-color: map.get($generalColors, "accentLight");

      article {
         color: map.get($generalColors, "fontColorLight");
         padding: 2rem 2.5rem;

         &:hover {
         ackground-color: map.get($theme, "accentDark");
      }
   }
}

   i {
      font-size: 1.7rem;
      margin-right: 1rem;
   }
}
```

