Squarespace gives users the ability to add their own custom CSS, custom fonts, and custom HTML code. It is highly advised that you take a methodical approach to the process of editing the Blessed Sacrament Parish (BSP) website. If you decide to use custom CSS, then you should write that code in an editor like Visual Studio Code. Then you can insert that code into the Squarespace website builder's custom CSS feature. 

If you decide to use your own fonts, then you should download those fonts, save them to a location you can easily retrieve them from, and then upload them to the "Custom Fonts" upload on the `Custom CSS` page.

The principle of backing up your code also applies to the Squarespace injection feature where you can add your own custom HTML.

---

You can add custom CSS to the `Pages/Website Tools/Custom CSS` page on the Squarespace website builder for BSP. You can add your custom CSS code to the editor on that page.

###### Custom CSS Page Editor
<img width="1381" alt="custom-css-example" src="https://github.com/user-attachments/assets/3f731e58-6534-4575-8aa9-d17759872a37" />

---

You can add your own fonts, if Squarespace does not already have what you want in their built-in font packs, by uploading them on the `Custom CSS` page. First download the font pack you want to use from Google Fonts or another site. Next, upload those fonts to your Squarespace website by clicking the "Custom Fonts" dropdown on the `Custom CSS` page and selecting the font files you downloaded. You can reference those uploaded fonts in your custom CSS editor. A code example for referencing uploaded fonts is shown below.

```css
/*
Custom Georgia Font.
*/
@font-face {
    font-family: 'georgia';
    src: url(https://static1.squarespace.com/static/6729b0f806e50148856a98b4/t/675a73f9f345d028f42feaaf/1733981177471/Georgia+Bold+Italic.ttf);
}

/*
Add the Georgia font to headings.
*/
h1, h2, h3, h4 {
    font-family: 'georgia';
}
```

###### Custom CSS Page Font Upload
<img width="1378" alt="custom-fonts-example" src="https://github.com/user-attachments/assets/5267362b-0374-40e1-b566-493913943f31" />

---

You can add custom HTML to the `Code Injection` page on the Squarespace website builder for BSP. You can add your custom HTML code to the different editors on that page depending on which aspects of your site you want to target. A code example for custom HTML code on this page is shown below. In this example, a `Font Awesome` content delivery network (CDN) is referenced in the `Header` editor for the website.

```html
<!-- Font Awesome Library CDN -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.1.1/css/all.min.css" integrity="sha512-KfkfwYDsLkIlwQp6LFnl8zNdLGxu9YAA1QvwINks4PhcElQSvqcyVLLD9aMhXd13uQjoXtEKNosOWaZqXgel0g==" crossorigin="anonymous" referrerpolicy="no-referrer" />
<!-- end Font Awesome Library CDN -->
```

###### Code Injection Page Editors
<img width="1380" alt="code-injection-example" src="https://github.com/user-attachments/assets/a77d7781-bc10-4e85-81dd-9de4c5347a3f" />

---

**Important:** In the BSP Squarespace website, there is a plugin called `LightBox`. The plugin is stored in the files of this repository. To read about how this plugin is inserted and used in a Squarespace site, please reference the following links:

- [Lightbox Purchase and Overview Page (already purchased for this project)](https://www.sqspthemes.com/plugins/p/ultimate-squarespace-lightbox-plugin)
- [How to Create a Lightbox (Resource)](https://forum.squarespace.com/topic/247611-how-to-create-a-lightbox-with-text-and-image-team-bios-page/)
- [Tutorial Video on Using Lightbox (2 minutes long)](https://www.youtube.com/watch?v=Y9eoDGDnuWs)

You can also download the files in this repository in order access the Lightbox `instructions.html` file (must be opened in a browser). This file will show you how to use and work with the Lightbox plugin in a given Squarespace project.

###### Lightbox Plugin Instructions File
<img width="1380" alt="lightbox-plugin-instructions" src="https://github.com/user-attachments/assets/195e3120-5c20-4703-8fda-68e4a98a9e50" />