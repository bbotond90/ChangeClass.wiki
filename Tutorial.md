In this page we are going to explore the basics of this little framework by examine the Example.html that you can find in the project.

I hope you will find it really useful. If you have any idea how to improve this description, just give a comment or send an email.

## Set up
At first step you have to download the main.js or main.min.js from the build folder and reference it in your page just before the closing `</body>` tag. Because it needs jQuery2 you have to reference it after jQuery.

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
    <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
    <script src="/ChangeClass/build/main.min.js"></script>

## Include some style

To be able to demonstrate the capabilities of ChangeClass we have to have some CSS style to play with. Do not worry I will use really simple ones.

Also, for the sake of simplicity I will use a tiny bit of [Bootstrap](http://getbootstrap.com/) classes to make our buttons looking good. If you do not want bootstrap you do not have to use it, but playing with its class can make things more fun. Include this code in your HTML's `<head>...</head>` section.

    <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
    <style>
        #example-div {
            border: 3px dotted;
            width: 300px;
            height: auto;
            margin: 10px;
        }
        .green {
            background-color: greenyellow;
        }
        .red {
            background-color: orangered;
        }
        .white {
            background-color: antiquewhite;
        }
        .empty {
            /*this is an empty class*/
        }
    </style>

We only focus on the classes ( .green , .red, .white, .empty ) as the ChangeClass name suggests.

Now we are ready to do some actual job.

## Triggers