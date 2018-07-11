* [AJAX Post](#ajaxpost)
* [AJAX Get](#ajaxget)
* [AJAX NodeMCU](#ajaxnodemcu)
* [jQuery Flash](#jqflash)
* [Date()](#dates)
* [CSS-Selectors](#csss)
* [Checkboxen](#chkbox)
* [Dynamic JSON](#djson)

## AJAX Post<a name="ajaxpost"></a>

```javascript
    $.ajax({
        url: "/api/Values",
        type: "POST",
        data: JSON.stringify($("#temper").val()),
        contentType: "application/json",
        beforeSend: function () {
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

        // for jquery autocomplete:
        response(flat);
    }).fail(function (xhr, textStatus, errorThrown) {
        alert("Fehler: " + errorThrown);
    });
```

## AJAX NodeMCU <a name="ajaxnodemcu"></a>

```javascript
$.ajax({
    url: nodeUrl + "/gettemp",
    type: "GET",
    contentType: "text/plain",
    beforeSend: function () {
        $("#mainLoader").show();
    },
    success: function (data) {
        $("#mainLoader").hide();
        $("#temp").html(data[0].temp.toFixed(1) + "°C");
    },
    error: function (jqXHR, textStatus, errorThrown) {

    }
});
```

## jQuery Flash <a name="jqflash"></a>
For the `background-color` effect <a href="https://github.com/jquery/jquery-color">jquery.color</a> is required.
```js
    jQuery.fn.flash = function (duration) {
        this.animate({ opacity: 0.25 }, duration / 2)
            .animate({ opacity: 1 }, duration / 2);
    };
```

## Date() <a name="dates"></a>

```js
// new date from unix ts
var ts = 1512084140; // 2017-11-30T23:22:20+00:00 in ISO 8601
var d = new Date(ts * 1000);

// get unix ts in browsers timezone
var ts = d.getTime() / 1000;

// get local date in browsers timezone
var dat = d.toLocaleString("de-CH");

// get "2017-12-01 23:55:01.125" in UTC
var datutc = d.toISOString().replace("T", " ").replace("Z", "");

// get "2017-12-01 23:55:01.125" in browsers timezone
var d = new Date(ts * 1000);
var tzoffset = (new Date()).getTimezoneOffset() * 60000; //offset in milliseconds
var localISOTime = (new Date(d - tzoffset)).toISOString().slice(0, -1).replace("T", " ");

// convert UTC-time from JSON to local time zone
function getLocalDate(d) {
    var dat = new Date(d);
    return dat;
}
```

## CSS-Selectors <a name="csss"></a>

```javascript
// E[foo]        an E element with a "foo" attribute (CSS 2)
// E[foo="bar"]  value is exactly equal to "bar" (CSS 2)
// E[foo~="bar"] value is a list of whitespace-separated values, one of which is exactly equal to "bar" (CSS 2)
// E[foo^="bar"] value begins exactly with the string "bar" (CSS 3)
// E[foo$="bar"] value ends exactly with the string "bar" (CSS 3)
// E[foo*="bar"] value contains the substring "bar" (CSS 3)
// E[foo|="en"]  value has a hyphen-separated list of values beginning (from the left) with "en" (CSS 2)

// Select all items with class=navigationText and whose href ends with the pagename
$('.navigationText[href$="' + location.pathname.substring(location.pathname.lastIndexOf("/") + 1) + '"]').css("color", "chocolate");
```

## Checkboxen <a name="chkbox"></a>

```javascript
$(".mybox").prop("checked", true);
$(".mybox").prop("checked", false);
$(".mybox").is(":checked");
```

## Dynamic JSON <a name="djson"></a>

```javascript
var device = devWidget.data("device");
data: JSON.stringify({ [device]: on ? "on" : "off" }),
```