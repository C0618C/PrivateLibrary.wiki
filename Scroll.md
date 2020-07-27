```javascript
$(document).on('scroll', function() {
    let clientHeight  = document.documentElement.clientHeight; //浏览器高度
    let scrollHeight = document.body.scrollHeight;
    let scrollTop = document.documentElement.scrollTop;

console.log( clientHeight,  scrollHeight,  scrollTop ,"\n", clientHeight+scrollTop )
});
```