* [Links](#links)
* [Base](#base)
* [Misc](#misc)
* [Bootstrap](#bootstrap)
* Navigation + Size detection
* Modal
* Center horizontally and vertically

## Links <a name="links"/>

* https://www.w3schools.com
* https://cloudfour.com/thinks/autofill-what-web-devs-should-know-but-dont/
* https://html.spec.whatwg.org/multipage/forms.html#autofill
* https://mdbootstrap.com/docs/jquery/forms/builder/
* https://bootsnipp.com/forms

## Base HTML5 <a name="base"/>

```html
<!DOCTYPE html>
<html lang="en-US" xmlns="http://www.w3.org/1999/xhtml">

<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Page</title>
    <!-- jQuery -->
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"
        integrity="sha384-vtXRMe3mGCbOeY7l30aIg8H9p3GdeSe4IFlP6G8JMa7o7lXvnz3GFKzPxzJdPfGK"
        crossorigin="anonymous"></script>
    <!-- Bootstrap 3 -->
    <!--
    <link href="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css" rel="stylesheet"
        integrity="sha384-HSMxcRTRxnN+Bdg0JdbxYKrThecOKuH5zCYotlSAcp1+c8xmyTe9GYg1l9a69psu" crossorigin="anonymous">
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"
        integrity="sha384-aJ21OjlMXNL5UyIl/XNwTMqvzeRMZH2w8c5cRVpzpU8Y5bApTppSuUkhZXN0VxHd"
        crossorigin="anonymous"></script>
    -->
    <!-- Bootstrap 4 -->
    <!--
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/css/bootstrap.min.css"
        integrity="sha384-zCbKRCUGaJDkqS1kPbPd7TveP5iyJE0EjAuZQTgFLD2ylzuqKfdKlfG/eSrtxUkn"
        crossorigin="anonymous">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-fQybjgWLrvvRgtW6bFlB7jaZrFsaBXjsOMm/tB9LTS58ONXgqbR9W8oWht/amnpF"
        crossorigin="anonymous"></script>
    -->
    <!-- Bootstrap 5 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0-beta1/dist/css/bootstrap.min.css"
          rel="stylesheet" integrity="sha384-0evHe/X+R7YkIZDRvuzKMRqM+OrBnVFBL6DOitfPri4tjfHxaWutUpFmBp4vmVor"
          crossorigin="anonymous">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0-beta1/dist/js/bootstrap.bundle.min.js"
            integrity="sha384-pprn3073KE6tl6bjs2QrFaJGz5/SUsLqktiwsUTF55Jfv3qYSDhgCecCxMW52nD2"
            crossorigin="anonymous"></script>
</head>

<body>
    <div class="container">

        <div class="row mt-3">
            <div class="col-md">
                <h1>Welcome</h1>
            </div>
        </div>

        <div class="row mt-2">
            <div class="col-md">
                <input type="text" class="form-control" placeholder="Lastname" autofocus autocomplete="off" />
            </div>
        </div>

    </div>
</body>

</html>
```

## Misc <a name="misc"/>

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

## Bootstrap <a name="bootstrap"/>
```html
<!-- Misc Stuff -->
<p>Geben Sie <code>Console.WriteLine</code> ein und drücken Sie <kbd>Ctrl+A</kbd>.</p>

<!-- A horizontal Form (https://www.w3schools.com/bootstrap/bootstrap_forms.asp) -->
<div class="row">
    <div class="col-sm-6">
        <form class="form-horizontal">
            <div class="form-group">
                <label for="vorname" class="control-label col-sm-2">Vorname:</label>
                <div class="col-sm-10">
                    <input type="text" placeholder="Vorname" class="form-control" id="vorname" />
                </div>
            </div>
            <div class="form-group">
                <label for="nachname" class="control-label col-sm-2">Nachname:</label>
                <div class="col-sm-10">
                    <input type="text" placeholder="Nachname" class="form-control" id="nachname" />
                </div>
            </div>
            <div class="form-group">
                <div class="col-sm-offset-2 col-sm-10">
                    <input type="submit" name="senden" value="Senden" class="btn btn-default" />
                </div>
            </div>
        </form>
    </div>
    <div class="col-sm-6"></div>
</div>
```

## Navigation + Size detection

```html
    <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="/">Test</a>
            </div>
            <div class="navbar-collapse collapse">
                <ul class="nav navbar-nav">
                    <li><a href="/">Home</a></li>
                </ul>
            </div>
        </div>
    </div>

    <div class="container-fluid">
        <div class="row">
            <div class="col-md-12" style="background-color: burlywood; height: 400px;">
                <p>We are on:
                    <span class="visible-xs-inline">xs</span>
                    <span class="visible-sm-inline">sm</span>
                    <span class="visible-md-inline">md</span>
                    <span class="visible-lg-inline">lg</span>
                </p>
            </div>
        </div>
    </div>
```

## Modal

```html
    <div id="setupModal" class="modal fade" role="dialog">
        <div class="modal-dialog">

            <!-- Modal content-->
            <div class="modal-content">
                <div class="modal-header">
                    <button type="button" class="close" data-dismiss="modal">&times;</button>
                    <h4 class="modal-title">Setup</h4>
                </div>
                <div class="modal-body">
                    <div class="form-group">
                        <label for="interval">Log Interval:</label>
                        <div class="input-group">
                            <input type="text" class="form-control" id="logInterval" />
                            <span class="input-group-addon">Minutes</span>
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-default" data-dismiss="modal">Cancel</button>
                    <button type="button" class="btn btn-primary" id="saveSetup">Save</button>
                </div>
            </div>
        </div>
    </div>
```

```js
// Events:
// show.bs.modal, shown.bs.modal, hide.bs.modal, hidden.bs.modal
$("#setupModal").on('show.bs.modal', function () {
});

$("#setupModal").modal("show");
$("#setupModal").modal("hide");
$("#setupModal").modal("toggle");
```

## Center horizontally and vertically
```css
.outer {
  display: table;
  position: absolute;
  height: 100%;
  width: 100%;
}

.middle {
  display: table-cell;
  vertical-align: middle;
}

.inner {
  margin-left: auto;
  margin-right: auto;
  width: 120px;
  /*whatever width you want*/
}
```

```html
<div class="outer">
  <div class="middle">
	<div class="inner" style="text-align: center;">
	  <!--<h1>The Content</h1>
	  <p>Once upon a midnight dreary...</p>-->
	  <img src="Asterix.jpg" style="width: 120px; height: 120px; border: 1px solid black;" />
	</div>
  </div>
</div>
```