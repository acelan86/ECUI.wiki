## domready, 调用init方法 （core）
### initEnv
   * 绑定全局接管事件 attachEvent(document, o, currEnv[o]);(:1701)
      1.click, mousedown, mouseup, mouseover, mouse move (:175)
      2.keydown, keypress, keyup(:1457)
      3.mousewheel(:1501)
   * 使用一个临时插入的节点来活的viewport的一些信息(:1713)

```javascript
insertHTML(
                    DOCUMENT.body,
                    'BEFOREEND',
                    '<div style="position:absolute;overflow:scroll;top:-90px;left:-90px;width:80px;height:80px;' +
                        'border:1px solid"><div style="position:absolute;top:0px;height:90px"></div></div>'
                );
                // 检测Element宽度与高度的计算方式
                o = DOCUMENT.body.lastChild;
                flgContentBox = o.offsetWidth > 80;
                flgFixedOffset = o.lastChild.offsetTop;
                scrollNarrow = o.offsetWidth - o.clientWidth - 2;
                removeDom(o);
```