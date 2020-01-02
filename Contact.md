# This is Contact page    
 **Video with image of html code**   
<p> <a href="https://www.youtube.com/watch?v=6A5EpqqDOdk" target="_blank"><img src="https://user-images.githubusercontent.com/59302789/71612560-412a5100-2bc7-11ea-9c65-947dac3e4a58.png" alt="IMAGE ALT TEXT HERE" width="270" height="100" border="10" /></a>  </p>    

<p> <a href="https://www.youtube.com/watch?v=6A5EpqqDOdk" target="_blank"><img src="https://user-images.githubusercontent.com/59302789/71653049-61d1e280-2d50-11ea-97f1-c55c1011adee.png" alt="Intel CLP Image" width="240" height="170" /> </a> </p>    

**Video with image of Markdown code**         

[![Image](https://user-images.githubusercontent.com/59302789/71612560-412a5100-2bc7-11ea-9c65-947dac3e4a58.png)](https://www.youtube.com/watch?v=6A5EpqqDOdk)       

**Only Image (markdown code)   
<p> &nbsp; </p>    

![Presentation](https://user-images.githubusercontent.com/59302789/71612560-412a5100-2bc7-11ea-9c65-947dac3e4a58.png "Image only")     


If you have to insert code in your document you have tree choiches:   

 1. inline code like this: `*Hello* **world!**"`
 2. fenced code blocks (you may use ` ``` ` or `~~~` 
   as delimiters): 
``` markdown
*Hello* **world!**
```
 3. indented code blocks


    *Hello* 
    
    **world**  
With this markup you can obtain *simple emhpasis* (usually rendered in italic text), **strong emphasis** (usually rendered in bold text), `source code` text (usually rendered in monospaced text), or ~~strikethrough~~ text (usually rendered with a line through     

Text between `<` and `>` that looks like an HTML tag is parsed as a raw HTML tag and will be rendered in HTML   

**Entities**  
some examples
  -`&amp;`  &amp;  
  -`&copy;` &copy;   
  -`&rarr;` &rarr;   

**Escaping**  
If you have to write something that would result in a Markdown vaild syntax, you can escape the first character of your expression (you may also escape any other punctuation character) with a`\`   
\*not emphasized\*   
\<br> not a tage  
\[not a link](/foo)   
\`not code`  
1\.not a list  
\*not a list  
\#not a header  
\[foo]:/url "not a referance"   

**Markdown also supports reference style links.**   
[link1]: http://test1.com/ "Cool!"    
[link2]: http://test2.com/ "Alright!"   

**Images are done the same way as links but with an exclamation point in front!**      
![MSC](https://user-images.githubusercontent.com/59302789/71616450-56f64100-2bdc-11ea-8e7d-bbc035b1e9b8.png "An MSC image")     

You can tell GitHub to ignore (or escape) Markdown formatting by using \ before the Markdown character.  
You can rename  \*our new project\* to \*our old project\*   
<p> This is Soft line break </p>  
<p> This is Hard line<br> break </p>    

<p><a href="http://www.google.com/search?q=Markup+(business)">www.google.com/search?q=Markup+(business)</a></p>
<p><a href="http://www.google.com/search?q=Markup+(business)">www.google.com/search?q=Markup+(business)</a>))</p>
<p>(<a href="http://www.google.com/search?q=Markup+(business)">www.google.com/search?q=Markup+(business)</a>)</p>
<p>(<a href="http://www.google.com/search?q=Markup+(business)">www.google.com/search?q=Markup+(business)))</a></p>  
<p><a href="http://www.google.com/search?q=(business))+ok">www.google.com/search?q=(business))+ok</a></p>  

<p><a href="http://www.google.com/search?q=commonmark&amp;hl=en">www.google.com/search?q=commonmark&amp;hl=en</a></p>
<p><a href="http://www.google.com/search?q=commonmark">www.google.com/search?q=commonmark</a>&amp;hl;</p>
