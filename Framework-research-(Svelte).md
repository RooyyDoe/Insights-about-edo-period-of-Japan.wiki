- [Svelte Cybernetically enhanced web apps](#svelte-cybernetically-enhanced-web-apps)
  - [What is Virtual DOM](#what-is-virtual-dom)
  - [Reasons why](#reasons-why)
  - [Boilerplate Research](#boilerplate-research)

# Svelte Cybernetically enhanced web apps

Svelte is a radical new approach to building user interfaces. Whereas traditional frameworks like React and Vue do the bulk of their work in the browser, Svelte shifts that work into a compile step that happens when you build your app.

Instead of using techniques like virtual DOM diffing, Svelte writes code that surgically updates the DOM when the state of your app changes.

As framework I got assigned Svelte, we needed to do some research about the background of this framework and why people use this framework instead of other ones. At first sight I thought it looked like Vue and when I did the tutorial it indeed looked very similar. It is an old framework that was not used that often and they renewed the website and got much attention for this. But because they are "new", there are no big communities around Svelte where you can ask questions about different errors or code snippets.

Code examples: [Code](https://svelte.dev/examples#hello-world)

Above all, Svelte.js is a Component Framework like React and Vue, but with an important difference. React uses a technique called VirtualDOM. In simple terms, React allows us to write a state-driven code which gets converted by a browser into an ideal javascript code. It can be a pain because most of the conversion happens in the browser whereas svelte converts the code into an ideal javascript code at build time rather than doing it at run-time. 

## [Bad Bitch Harris](https://twitter.com/Rich_Harris)

This is the creator of Svelte and of course he did not do it alone. He and the community of Svelte helped with this project. This open source framework is getting updates frequently. They are also saying that they want to add new features and that they are busy with implementing these features. Next to this Rich Harris is very active on his twitter feed and tells a lot of new stuff about Svelte on that platform. There is also a github page and a discord server where you can ask certain questions about Svelte and help with growing a community around this framework. Svelte is also very open to the people that want to help build on Svelte and improve it.

## [What is Virtual DOM](https://svelte.dev)

Manipulating Real DOM is slow. Let’s say we have a list with ten items in it. When one item gets changed, we need to re-render all the ten items. Consider a modern website where we have lots of DOM manipulation which will make the application slow. 

To solve this problem, React Team came up with a solution of Virtual DOM which is similar to DOM Objects, but it lacks the ability to change anything on the screen.

Every Virtual DOM Object is mapped with the Real DOM Objects. Instead of Manipulating the Real DOM, Virtual DOM gets changed. 

## [Reasons why developers think svelte is awesome](https://medium.com/@arxpoetica/top-5-reasons-you-should-use-svelte-on-your-current-project-right-now-e2f6835e904f)

* As outlined above, Svelte is the framework that best meets the API of the web. It does its best to adhere to standard, and really only builds on what exists, doesn’t invent anything new like JSX.
* Along with point 1, because Svelte follows the web’s lead, learning Svelte is ridiculously easy. It takes no longer than 5 minutes to grok, and no longer than an hour or so to get fully up and running.
* The performance is rock solid—Svelte is often beating out other frameworks on UI and JS speed. And it’s increasingly used in production on various popular and traction heavy sites.
* It’s the “disappearing framework.” This feature is probably Svelte’s greatest innovation, and every framework should (and many are trying to) adopt it. There are zero client-side dependencies. Zilch. None. Just the end JS of the component itself.
* Common to other prominent frameworks, Svelte enforces single-file components to help organize things.
* Out-of-the-box scoped styles. No need to ever worry again about chaotic cascading styles. Everything is scoped directly to the component.
* Svelte ditches legacy browsers, but also has a straightforward approach to handling legacy, if needed.
* Svelte’s mission is to prioritize the end user over the developer. This means, as mentioned above, everything is written in native HTML, CSS, and JavaScript. No weird mashups. In terms of ethics, the average HTML citizen (people who are not engineers, but still need to write code) can understand Svelte. This also means download sizes are massively reduced in both small and large projects, but, equally important:
* Because of keeping with existing standards, the developer experience is truly remarkable. The legos just fit.
* Svelte might be the only JavaScript framework to warn you when you’ve missed some accessibility standard. How? Because it’s a compiler, and can do a bunch of things that non-compiler frameworks can’t do.
* This one’s just a tease: Svelte might entirely change the WebGL terrain in the future. Want to know more? Come over to the Discord channel and ask, become involved, contribute, etc. etc.

## Boilerplate Research

Svelte has a standard boilerplate on there github repository. In articles I read about this framework they always tell you that you do not really need a boilerplate for svelte or they just do not want you to use one, but of course you can always make one yourself. I used the standard boilerplate that they made for Svelte projects. I made my own template on github with this boilerplate and changed the map structure and added a couple extensions like linters and a testing server. In the future there will be more added to this template, but for now I want to start coding and figure out how Svelte works.

![Pankod](https://madewithnetwork.ams3.cdn.digitaloceanspaces.com//spatie-space-production/3505/svelte-boilerplate.jpg)

Svelte also has a popular boilerplate that a lot of people use that work with Svelte. It is called [Pankod](https://pankod.github.io/svelte-boilerplate/docs/structure) I did not want to use this because it had a lot of features I did not know anything about and if I needed to explain them I would probably fail my course. This is the setup of the boilerplate:

* **Svelte** - Component framework which compiles your code to tiny, framework-less vanilla JS.
* **Built-in Project CLI-** Create component, style and test files with one command by using built-in cli.
* **Sass/Scss** - CSS preprocessor, which adds special features such as variables, nested rules and mixins * (sometimes referred to as syntactic sugar) into regular CSS.
* **PostCSS/autoprefixer** - A plugin to parse CSS and add vendor prefixes to CSS rules using values from * Can I Use.
* **Babel** - The compiler for next generation JavaScript.(babel/polyfill included)
* **Eslint** - The pluggable linting utility.
* **dotenv .config** - Expose environment variables to the runtime config of Next.js
* **Jest** - Javascript testing framework , created by developers who created react
* **testing-library** - Simplifies the use of dom-testing with Svelte components & applications.
* **webpack** - A static module bundler for modern JavaScript applications.
* **fetch** - A promise-based mechanism for programmatically making web requests in the browser.