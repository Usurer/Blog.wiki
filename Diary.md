### Jul 15 2017
Huh. So I've been worrying that I'm moving kinda slow. It seems that my mistake was a lack of a plan - it's not enough to have tickets on kanban board - the whole thing should be planned in sprints with min valuable product target. First thing now is to plan MVP I can do in, say, 1 week. 

### Jul 13 2017
I've spent some time to understand the identification code that was provided by MVC template. The whole think is a bit complicated to me - I have to read the code at least - but it works, so it's ok for now.
While I was adding a Log Off button, I've found that Log Off action requires POST - which is obvious - but that means that I can't simply use `<a href="LogOff">` Alternatives are:
- ajax
- form + submit button
- form + `<a>` + script to submit form on click
Template uses the latter:

```cshtml
    using (Html.BeginForm("LogOff", "Account", FormMethod.Post, new { id = "logoutForm", @class = "navbar-right" }))
    {
    @Html.AntiForgeryToken()

    <ul class="nav navbar-nav navbar-right">
        <li>
            @Html.ActionLink("Hello " + User.Identity.GetUserName() + "!",
              "Index",
              "Manage",
              routeValues: null,
              htmlAttributes: new { title = "Manage" })
        </li>
        <li>
          <a href="javascript:document.getElementById('logoutForm').submit()">Log off</a>
        </li>
    </ul>
    }
```

But I didn't like this js in href, and decided to use <button> styled as a link (thanks Bootstrap). After implementing it I found that this Log Off link doesn't really fit into navigation menu - I suppose it should be somehow separated visually. [Link to working item](https://ivvlg.myjetbrains.com/youtrack/issue/BLOG-30)

***

Now I want to enable Login functionality from localhost only. Remote users shouldn't even be able to see the Login button and receive 404 for /Account/Login. How can I do it? 
1. Move editing functions to a separate application, available only from localhost by setting IIS properly.
2. Add a special parameter to request via IIS (is it possible?). I should make sure that malefactor won't be able to send this param in request.
3. Achieve the same as in no.2 but via module or OWIN middleware.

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