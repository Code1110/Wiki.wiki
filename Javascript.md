* [AJAX Post](#ajaxpost)
* [AJAX Get](#ajaxget)

##AJAX Post<a name="ajaxpost"/>
```js
    $.ajax({
        url: "/api/Values",
        type: "POST",
        data: JSON.stringify($("#temper").val()),
        contentType: "application/json",
        beforeSend: function ()
        {
            $("#info").html("Sende")
        }
    }).success(function () {
        $("#info").html("OK");
    }).error(function (jqXHR, textStatus, errorThrown) {
        $("#info").html("Fehler: " + textStatus + " " + errorThrown);
    });
```

##AJAX Get<a name="ajaxget"/>
```js
    $.ajax({
        url: serviceUrl,
        data: { plz: 3097, onlyActive: true }
    }).done(function (r) {
        var flat = [];

        $.each(r.d, function (index, value) {
            flat.push({ label: value.Plz + " " + value.Ort, value: value.Plz, objekt: value });
        });

        response(flat);
    }).error(function (xhr, textStatus, errorThrown) {
        alert("Fehler: " + errorThrown);
    });
```