Hugo is a lightning fast static site generator. 

It has two big advantages over writing plain HTML. First, it allows using Markdown to write the content which is massively more human-friendly than HTML. Second, it provides templates to automate the creation of HTML files. This way, often repeated elements like the header, the footer, the navigation bar and so on can be extracted into separate files and referenced from other documents. 

# Sources

## Useful documentation

- [[Install](https://gohugo.io/installation/)](https://gohugo.io/installation/)
- [[Quick start](https://gohugo.io/getting-started/quick-start/)](https://gohugo.io/getting-started/quick-start/)
- [[Directory structure](https://gohugo.io/getting-started/directory-structure/)](https://gohugo.io/getting-started/directory-structure/)

## Books

- “Build websites with Hugo: fast web development with Markdown” is nice and available through the TUM library. It is structured like a tutorial: the book teaches through an example of a small example website with code snippets that you can copy to follow along.

# Notes on Hugo

## Where are the actual HTML files?

The `themes` folder largely reflects the structure of the main folder. Everything that relates to the look of the webpage and not the content should be located in the `themes` folder. All the html stuff is located in `themes/layouts`. 

Per default, `themes/layouts` contains the folders `_default` and `partials`. The file `_default/baseof.html` is the file which contains the most outer-level html definitions. This is the backbone for the most pages. 

The files in `partials` contain html-snippets which describe smaller parts of the full page - things like the header and the footer. 

Therefore, the `_default/baseof.html` file can look like this:

```html
<!-- _default/baseof.html -->

<!DOCTYPE html>
<html>
{{- partial "head.html" . -}}

<body>
    {{- partial "header.html" . -}}
    <main>
        {{- block "main" . }}{{- end }}
    </main>
    {{- partial "footer.html" . -}}
</body>

</html>
```

Where the things in the double curly-brackets will be auto-completed with the content from the partial files - in this case, `partials/header.html` and `partials/footer.html`. 

Another two important types of files are `single.html` and `list.html`. The first contains the default representation of a standalone page, the second contains a representation of a list of all pages - for example, a list of all blog posts.

## Different types of content

Hugo is very good about dealing with different types of content: blog posts, documentation, simple “standalone” pages and so on. It allows to create different views of the same content type; the typical example here is a list view of the blog post which is used whenever you want to list all blog posts on a single page. 

There are no predefined content types and a type can be anything you want. In our case, we have the `posts` content type for explorables. Explorables have their own structure and design which is stored in `themes/papermod/layouts/posts/single.html`. 

In our case, we also have subsections like basics, intermediate and advanced. This is not something that Hugo supports natively and is a bit of a hack from our side. The `index.md` files of the subsections have a cascading YAML, for example: 

```
cascade:
    subsection: "Basics"
    subsection_order: 1
```
All pages in the "Basics" category inherit those properties. Then, we use those properties to organize pages into subsections. 