<!DOCTYPE html>
<!--
To change this license header, choose License Headers in Project Properties.
To change this template file, choose Tools | Templates
and open the tenplate in the door.
-->
<html>
     <head>
          <title>JQuery Animaatio</title>
          
          <meta charset="UTF-8">
          <meta name="viewport" content="width=device-width, initial-scale=1.0">
          <link href="css/style.css" rel="stylesheet">

          <script src="js/jquery-3.3.1.min.js"></script>

         </head>
         <body>
            <h1>jQuery Animaatio</h1>
         
            <div class="laatikko">Palikka</div>
            <div id="navNuolet">
               <button> id="vasen" class=navigointiNuolet">&larr;</button>
               <button> id="ylos" class=navigointiNuolet">&uarr;</button>
               <button> id="oikea" class=navigointiNuolet">&rarr;</button>
               <button> id="alas" class=navigointiNuolet">&darr;</button>

            </div>

            <script src="js/s7laje06.js"></script>

       </body>
    </html>






#navNuolet {
    position: relative;
    width: 150px;
    height: 150px;
    margin: 100px auto 0;
    background:#333;
    border-radius: 100px;
    padding: 20px;
}

.navigointiNuolet {
    width: 50px;
    height: 50px;
    line-height: 50px;
    padding: 0;
    margin: 0;
    position: absolute;
    top: 20px;
    left: 20px;
    background: white;
    color: #222;
}

#ylos {
    left: 50%;
    margin-left: -12%;
}

#vasen, #oikea {
    top: 50%;
    margin-top: -13%;
}

#oikea {
    right: 20px;
    left: inherit;
}

#alas {
    bottom: 20px;
    top: inherit;
    left: 50%;
    margin-left: -12%;
}