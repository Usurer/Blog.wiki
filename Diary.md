### Jul 12 2017
I've found (suddenly!) that I have to override Bootstrap stylings for nav links and, obviously, that's just a beginning. I suppose that I should look for a way to get simplified version of Bootstrap theme to prevent this overrides.

### Jul 11 2017
I've tired of manually starting Gulp each time I open the project, so I set up VS Task Runner Explorer to start it for me. Since Gulp is installed locally I had to add its path into `Tools -> Options -> Web Package Management -> External Web Tools`. Sadly it didn't work with environment variables like `$(SolutionDir)`, so I had to use the full path. Good thing is - it's not reflected in any git-controlled files.

### Jul 10 2017
Making new post page better.
Added intagration with a GitHub repo - it's cool.

### Jul 08 2017
Spent helluva time trying to style header menu. I wanted these "About" and so on links to stick to their container bottom, but when I added the class with `position: absolute; bottom: 0`, links did disappear. It turns out that container that has only absolute positioned will set it's height to 0. To overcome this I should either have at least one `postion: relative` element inside, or set `height` explicitly. Wonder if there's any good non-hacky solution. Probably should switch to flexbox.
For now I've managed to do it via absolute positioning, but it made me to add more wrappers to have parent with `postion: relative`. I've also moved header styles to a separate SCSS file.
**Note:** The task for layout HTML seems to be huge - I'm already working days on it. If task takes more then 2-3 days, it should be cut to subtasks.
Set up a remote repo at https://github.com/Usurer/Blog

### Jul 07 2017
I was pretty confused while working on BLOG-8 regarding DbContext best practices. It seems that the whole thing isn't very clear - different ways to organize things are used around and everything becomes damn complicated when threads or multiple DB Contexts arrive. So for now I'm gonna stick to something as easy as possible - I don't want to blocked while searching for an ideal solution.
I've decided to init Context on request start and added proper Event Handler to `MvcApplication.Application_Start()` method - that caused and exception. It seems that event handlers should be added in `MvcApplication.Init()`.
Created BLOG-16 - I have to find the best way to post new content and update the page after it. Good old form submit seems to be the best solution here, but I wonder if this could be handled in a better way via js.