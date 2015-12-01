# Example 1

This is how I implement timeago in my JavaScript code:

```javascript
    function activate_timeago()
    {
        $('.timeago').each(function()
        {
            var $this = $(this);
            if ($this.data('active')!='yes')
                {
                    $this.timeago().data('active','yes');
                }
        });
        setTimeout(activate_timeago, 60000);
    }
```

This iterates through every element with the timeago class and checks if it has timeago activated. If it doesn't, it activates it. This check ensures that it is not activated multiple times on the same element, which can slow things down.

Alternatively:

```javascript
    $('.timeago-new').timeago().removeClass('timeago-new')
```

# Switch between time ago and back

Timeago is super neat when it comes to reading text, but sometimes you need to copy text block to an email and then not relative time is more appropriate.

```javascript
$('abbr.timeago').timeago().click(function() {
  var $el = $(this);
  // on click toggle between views
  var old = $el.attr('title');
  $el.attr('title', $el.text());
  $el.text(old);
});
```

See ticket [#250](https://github.com/rmm5t/jquery-timeago/issues/250) for more details