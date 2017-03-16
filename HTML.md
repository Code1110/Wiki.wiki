* Links
* Base

## Links

* https://www.w3schools.com
* https://cloudfour.com/thinks/autofill-what-web-devs-should-know-but-dont/
* https://html.spec.whatwg.org/multipage/forms.html#autofill

## Base HTML5

```html
<!DOCTYPE html>
<html lang="en-US">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Page</title>
    <link rel="stylesheet" href="styles.css" />
    <script src="https://code.jquery.com/jquery-3.1.1.min.js"></script>
</head>
<body>
    <img src="html5.gif" alt="HTML5" style="width:128px; height:128px" />
    <input type="text" placeholder="Lastname" autofocus autocomplete="off" />
</body>
</html>
```

# Misc

```html
<body>
    <script>
        $(document).ready(function () {
            $("body").append($("<ul/>").attr("id", "myUl")
                     .append($("<li/>").attr("id", "myLi").addClass("hene").html("Test")));

            $("#cboItems").change(function () {
                console.log($(this).val());
            });

            $("#myLi").click(function () {
                if ($(this).hasClass("hene")) {
                    $(this).addClass("wale").removeClass("hene");
                }
                else {
                    $(this).addClass("hene").removeClass("wale");
                }
                
            });
        });
    </script>

    <select id="cboItems">
        <option value="">none</option>
        <option value="m1">Menu 1</option>
        <option value="m2">Menu 2</option>
        <option value="m3">Menu 3</option>
    </select>

</body>
```