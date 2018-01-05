# Welcome to GTIS Website's guidelines!
## Most of the shit can be figured out on your own in the actual html files but it's easier this way.                                            

--------

### GUIDELINES  
  
**You must follow the spacing conventions.**  
Type in a new line for every new element.  
Children nested parent elements should have a margin with one extra tab space than the parents'.  
Refer to template html and css for beautiful formatting.  

  
Follow the four colours used in the navigation bar. Yellows for accents and dark green for backgrounds. Use the light green as little as possible.  
  
Create your own css file but use weird and outlandish names so no overlap occurs.  
  
Use id for one-time applications and class for when you need multiple instances of the style.  
  
When possible, code is to be shortened as much as it allows.  
X padding-top: 10px; padding-right: 5%; padding-bottom: 3px;  
O padding: 10px 5% 3px 0;  
X border-style: solid; border-color: black; border-width: 1px;  
O border: 1px solid black;  
  
  
Think of responsiveness when coding. You will still be the one making the mobile versions, at the end of the day. This is especially true for horizontal measures such as width, left right padding and margin.  
X width: 1280px;  
O width: 100%;  
  
  
Body text: Crimson Text, 14pt, black  
Paragraph heading: Lato, 14pt, black, all uppercase, 1px letter-spacing  
Page title: Lato, 36pt, black, 700 font-weight  
_refer to actual template for better reference_  
  
***


**TEMPLATE A**  

The most common template used across pages, mainly for information peppered with pictures.  
[Click to see picture](https://imgur.com/a/Wm5TU)  
![](https://imgur.com/a/Wm5TU)  
  
All content must be placed inside the wrapper named #wrapper.  

**Page title > divider line > paragraph heading > body text**  
_refer to style.css for actual styling_  

_Page title_  
CSS name: h1.pagetitties  
  
  
_Divider line_  
CSS name: #divi  

_Paragraph heading_  
CSS name: h2.headertits  
  
_Body text_  
CSS name: p.peckertext  
Note: the body text is placed inside a wrapped called .peckerwrapper  