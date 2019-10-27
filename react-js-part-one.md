JSX is kind of like object literals but but for creating DOM elements. It allows for righting out html in a js file without your linter freaking out and allows you to feed in js variables using {} to denote a veritable.  JSX is not a requirement for React but it is highly recommend.  

JSX can get dificult to read and so it is best to split it up over multiple lines for readability.  Basically if you wouldn't do a string concat don't do JSX. 

Don't use quotes when making HTML using JSX IF YOU ARE USING {} even in cases where you would put them in vanilla HTML.  IF you put in a string use quotes like normal. 

Even thought HTML is being built use camelCase because it's being stored in all js files.

Don't worry about someone injecting code using XSS (cross-site-scripting) attacks.  React has built ins to prevent this by escaping any injected values.    