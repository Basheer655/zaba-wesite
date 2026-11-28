ZABA Data & Airtime Website

Project Name and Description

This is an HTML-only website called ZABA. It is a simple site where users can come to buy cheap data bundles and airtime for different Nigerian networks like MTN, Glo, Airtel, and 9mobile.

Pages Included

Here are the pages I built and what they do:

 index.html - This is the homepage. It has the main welcome text, a step-by-step list on how to use the site, and a link to register.
 about.html - This page talks about the company, has a picture of the team, and explains some of our data terms using a description list.
 services.html - This is the main page where I put all the data plan tables and the airtime forms.
 blog.html - A simple page showing recent news and articles.
 contact.html - This page has our email link, a WhatsApp image link, and a form where people can write messages to us.
 pages/application.html - This is the registration form where new users create an account.

HTML Features Used

 Semantic Tags: I used <header>, <nav>, <main>, <footer>, <section>, and <article> to structure the pages properly instead of just using <div> everywhere.
 Lists: I used <ul> for the navigation menu and ingredients, <ol> for the numbered steps on the homepage, and <dl> for explaining data terms on the about page.
 Tables: I used <table> with <caption>, <thead>, <tbody>, <tfoot>, and scope attributes to show the data plans.
 Forms: On the application and contact pages, I used <form>, <fieldset>, <legend>, text inputs, email, telephone, <select>, radio buttons, checkboxes, and <textarea>. I made sure to connect every <label> to its input using for and id so it is accessible.
 Media: I used <figure> and <figcaption> for images, and made sure all my <img> tags have good alt text.
 Links: I have internal links connecting the pages, external links, a mailto: email link, and a fragment link (#how-to-buy) on the homepage that jumps to the bottom of the page.
 No CSS or JavaScript: Everything is plain HTML.

What I Learned

I learned how to connect many pages together without breaking the navigation. I also learned a lot about accessibility, especially how to use for and id to connect labels to form inputs, and why it is important to use scope="col" and scope="row" in tables so screen readers can read the data properly.

Challenges Encountered

 My biggest challenge was figuring out the file paths. Linking from pages/application.html back to index.html was confusing at first until I learned that I need to use ../index.html to go up one folder.
 I had a problem where my form submit button was sitting outside the <form> tag, so it wasn't working. I had to put it back inside.
 While validating with W3C, I found out I made some mistakes. For example, I closed some <th> tags with </td>, and I accidentally nested an <h1> inside another <h1>. I had to go back and fix all of those.

Resources and Media Attributions

 The WhatsApp icon I used on the contact page is from WhatsApp Brand Resources.
 The team photo on the about page is a placeholder image that I own.
 I used the W3C Nu HTML Checker to validate all my HTML files and make sure there were no errors.