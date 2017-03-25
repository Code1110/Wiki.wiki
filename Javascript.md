* [AJAX Post](#ajaxpost)
* [AJAX Get](#ajaxget)
* [jQuery Flash](#jqflash")

## AJAX Post<a name="ajaxpost"></a>

```javascript
    $.ajax({
        url: "/api/Values",
        type: "POST",
        data: JSON.stringify($("#temper").val()),
        contentType: "application/json",
        beforeSend: function ()
        {
            $("#info").html("Sende")
        }
    }).done(function () {
        $("#info").html("OK");
    }).fail(function (jqXHR, textStatus, errorThrown) {
        $("#info").html("Fehler: " + textStatus + " " + errorThrown);
    });
```

## AJAX Get<a name="ajaxget"></a>

```javascript
    $.ajax({
        url: serviceUrl,
        data: { plz: 3097, onlyActive: true }
    }).done(function (r) {
        var flat = [];

        $.each(r.d, function (index, value) {
            flat.push({ label: value.Plz + " " + value.Ort, value: value.Plz, objekt: value });
        });

        response(flat);
    }).fail(function (xhr, textStatus, errorThrown) {
        alert("Fehler: " + errorThrown);
    });
```

## jQuery Flash <a name="jqflash"></a>
For the `background-color` effect jquery.color is really required.
```js
    jQuery.fn.flash = function (duration) {
        this.animate({ opacity: 0.25 }, duration / 2)
            .animate({ opacity: 1 }, duration / 2);
    };
```