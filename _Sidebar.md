## Google Analytics

> Hugo [docs](https://gohugo.io/templates/internal/#google-analytics), detailed [article](http://cloudywithachanceofdevops.com/posts/2018/05/17/setting-up-google-analytics-on-hugo/)

Adding GA boils down to pasting a built-in *template* into `<head>` (whichever template holds that tag.)



> **IMPORTANT**
>
> Make sure to properly position `googleAnalytics = "UA-123-45"` in`confit.toml` file.
>
> It should be at the top.