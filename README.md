Blog Preview Card Solution
This is a solution to the Blog Preview Card challenge on Frontend Mentor.

Overview
The Challenge
Users should be able to:

View the optimal layout for the card depending on their device's screen size.

See hover and focus states for all interactive elements on the page (e.g., active state on the title).

Desktop Design
The finished component features a clean, responsive card centered on a yellow background with a custom offset drop shadow.

My Process
Built With
Semantic HTML5 - Standard structural tags (<main>, <article>, <time>)

CSS Custom Properties - Centralized theme colors and styling variables

CSS Flexbox - Used for centering the card component on the viewport and aligning the author metadata in a single row

Mobile-first workflow - Built for smaller screens first, scaled smoothly using relative units (rem, em)

Key Code Snippets

HTML structure for the author section:

HTML
<div class="author">
  <img 
    src="./assets/images/image-avatar.webp" 
    alt="Greg Hooper" 
    class="author-img"
  >
  <span class="author-name">Greg Hooper</span>
</div>

CSS implementation for alignment and rounded avatar:

CSS
.author {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: 1.5rem;
}

.author-img {
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  object-fit: cover;
}

.author-name {
  font-size: 0.875rem;
  font-weight: 800;
  color: hsl(0, 0%, 7%);
}
