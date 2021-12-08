using semantic-ui
up is body
```
.ui.padded.grid
    .row.scroll-toggle
      .column.scroll-toggle__list.srm(style="overflow-x:auto;")
        table.ui.striped.selectable.unstackable.table
```
inside is table element
```
tfoot(style="position:fixed;bottom:0;")
              tr 
                td.slt
                  button.scroll-toggle__button.scroll-toggle__button--left.srbton
                    i.caret.square.left.outline.icon
                //td.srbu(style="background:#ffc0cb77;") 
                td.srb(style="padding:0px;border:0px;")
                  .srbu(style="background:#ffc0cb77;width: 0px;float: left;") &ensp;
                  .srbm(style="background:#ddb98bff;width: 0px;float: left;border-radius:3px;-webkit-box-shadow: inset 0 0 3px #00f;-moz-box-shadow: inset 0 0 3px #00f;box-shadow: inset 0 0 3px #00f;") &ensp;
                  .srbd(style="background:#ffc0cb77;width: 0px;float: left;") &ensp;
                //td.srbd(style="background:#ffc0cb77;") 
                //-important up number!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
                td.srt
                  button.scroll-toggle__button.scroll-toggle__button--right.srbton
                    i.caret.square.right.outline.icon
```
end

and
need js
```
class ScrollToggle {
    constructor(element) {
        this.container = element;
        this.toggles = this.container.querySelectorAll('.scroll-toggle__button');
        this.list = this.container.querySelector('.scroll-toggle__list');
        this.listItems = this.list.querySelectorAll('.scroll-toggle__list-item')
        this.scrollValue = 0;
    }
    init() {
        this.toggles.forEach(toggle => {
            toggle.addEventListener('mousedown', (e) => {
                this.move(e.target);
            })
            toggle.addEventListener('mouseup', (e) => {
                this.stop();
            })
        });
        scrollbarDIYinit(this.scrollValue, this.list.scrollWidth - this.list.clientWidth);
    }
    move(target) {
        if (target.classList.contains('scroll-toggle__button--right') || (target.tagName.toUpperCase() === 'I' && target.parentElement.classList.contains('scroll-toggle__button--right'))) {
            this.interval = setInterval(() => {
                this.list.scrollLeft += 1;
            }, 1);
        } else {
            this.interval = setInterval(() => {
                this.list.ScrollLeft = this.scrollValue;
                this.list.scrollLeft -= 1;
            }, 1);
        }
        scrollbarDIYinit(this.scrollValue, this.list.scrollWidth - this.list.clientWidth);
    }
    stop() {
        if (this.list.scrollLeft > 0) {
            this.scrollValue = this.list.scrollLeft;
        }
        clearInterval(this.interval);
    }
}

document.querySelectorAll('.scroll-toggle').forEach(el => {
    console.log('[debug] 1');
    const scrollToggle = new ScrollToggle(el);
    console.log('[debug] 2');
    scrollToggle.init();
    console.log('[debug] 3');
})

function scrollbarDIYinit(scrollnumber, totalSR) {
    var sn = 0;
    var tsr = totalSR ? totalSR : 1;
    if (scrollnumber) { sn = scrollnumber; }
    var moth = document.getElementsByClassName('srm')[0].offsetWidth;
    var bt1 = document.getElementsByClassName('srt')[0].offsetWidth;
    var bt2 = document.getElementsByClassName('slt')[0].offsetWidth;
    var ans = moth - bt1 - bt2;
    document.getElementsByClassName('srb')[0].style.width = `${ans}px`;
    var sbrw = document.getElementsByClassName('srb')[0].clientWidth;
    console.log(sbrw);
    var cu = sbrw * 0.95 * sn / tsr;
    var cm = sbrw * 0.05;
    var cd = sbrw - cu - cm;
    console.log(cu); console.log(cm); console.log(cd);
    document.getElementsByClassName('srbu')[0].style.width = `${cu}px`;
    document.getElementsByClassName('srbm')[0].style.width = `${cm}px`;
    document.getElementsByClassName('srbd')[0].style.width = `${cd}px`;
}

```