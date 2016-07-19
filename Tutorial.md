In this page we are going to explore the basics of this little framework by examine the Example.html that you can find in the project.

I hope you will find it really useful. If you have any idea how to improve this description, just give a comment or send an email.

## Set up

At first step you have to download the main.js or main.min.js from the build folder and reference it in your page just before the closing `</body>` tag. Because it needs jQuery2 you have to reference it after jQuery.

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
    <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
    <script src="/ChangeClass/build/main.min.js"></script>

## Include some style

To be able to demonstrate the capabilities of ChangeClass we have to have some CSS style to play with.
Do not worry I will use really simple ones.

Also, for the sake of simplicity I will use a tiny bit of [Bootstrap](http://getbootstrap.com/) classes to make our buttons looking good. If you do not want bootstrap you do not have to use it, but playing with its class can make things more fun. Include this code in your HTML's `<head>...</head>` section.

    <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
    <style>
        #example-div{
            border: 3px dotted;
            width: 300px;
            height: auto;

            margin: 10px;
        }

        .green{
            background-color: greenyellow;
        }

        .red{
            background-color: orangered;
        }

        .white{
            background-color: antiquewhite;
        }

        .empty{
            /*this is an empty class*/
        }

    </style>

We only focus on the classes ( .green , .red, .white, .empty ) as the ChangeClass name suggests.

Now we are ready to do some actual job.

## Triggers

Do not worry, these are only elements that you can click on. Can be almost any HTML element, but we are going to use buttons for this demo.

### Our first button

Let's take a look at the next bit of HTML

    <button type="button" class="btn btn-success"
            change-class-to="GreenDesign">
        Go green
    </button>

You can see a `<button>` with the `type="button"`. It could be a simple `<div></div>` element too without any type. But it is more elegant. Also you see `class="btn btn-success"`. These are Bootstrap classes to make our buttons looking good. Nothing fancy, so far it is simple html.

The interesting part is the `change-class-to` attribute that we use to decorate this button. This is the entry point of the application. This is the place where ChangeClass starts to work. You can give a value ( `change-class-to="GreenDesign"` ) for this attribute to reference all HTML elements who will change its classes when you click on this button. You can give any name you would like.

### Have more than one

To be able to see how it is working we should include more than one of these. It is a good idea to have at least two of these: the default view and one to change to. In this way you can change between these designs. Of course you can have only one, but in that case you will change your original style on a click and you won't be able to go back ever again.

To continue, let's add some more buttons to listen to. If you were creating your buttons to cover all of the styles we defined earlier,  you should have something like this:

    <button type="button" class="btn btn-success"
            change-class-to="GreenDesign">
        Go green
    </button>

    <button type="button" class="btn btn-danger"
            change-class-to="RedDesign">
        Go Red
    </button>

    <button type="button" class="btn btn-secondary"
            change-class-to="DefaultWhite">
        Go Default white
    </button>

    <button type="button" class="btn btn-link"
            change-class-to="EmptyClass">
        Go Empty Class
    </button>

## Change Class on elements. Be creative !

To keep things simple, we will use only one `div` to demonstrate how you can use ChangeClass. Do not be afraid to use more than one element with the same `change-class-*` attributes on it, once you placed them on elements, all will listen to your buttons.

    <div class="white"
         change-class-GreenDesign="green"
         change-class-RedDesign="red"
         change-class-DefaultWhite="white"
         change-class-EmptyClass="empty">
        Example div
    </div>

In this bit of HTML you see a `div` element that by default uses the class white. Also you can see many of `change-class-*` attributes. The * is a placeholder for the names that you declared before on the buttons in the `change-class-to="*"` attribute.
You can have many of these attributes in the targeted elements. More is more creative :+1: 

Be careful, these names are case sensitive so if you declared `change-class-to="GreenDesign"` you have to use `change-class-GreenDesign`. If you would use `change-class-greendesign` it would not work!

Also you can see that these attributes containing CSS classes. For example `change-class-RedDesign="red"` contains the `.red` class. But it could also contain Bootstrap classes too like `change-class-RedDesign="col-sm-5 col-sm-offset-2 col-md-6 col-md-offset-0 red"` if you would like. Do not be afraid to use your imagination.

## What is next?

You just have to save it, open it up in a browser if you did not so far, click on buttons and enjoy the picture you created! It is dynamic!

## Make it empty pattern

In the `div` element above you can spot a `change-class-EmptyClass="empty"` attribute. If you want to clear an HTML element you do not have to create a class that contains nothing. If your only goal is to make the `css=""`, you can use `change-class-EmptyClass=""` or you can also use `change-class-EmptyClass` without passing anything to this attribute. Because ChangeClass is only copy-pasting the `change-class-*` attributes values to the  `css=" "` attribute, if you leave these values empty, it will remove everything from the `css` attribute and inject nothing.


