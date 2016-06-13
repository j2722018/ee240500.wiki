# 草履蟲趨光性

## 概念
在網頁上做出一隻草履蟲，讓他會隨著三軸加速器移動

## 實作情況
去借了一本書學習一點javascript以便之後改code，在剛開始時還不太清楚怎麼起頭，在網路上找source code很久，最後找到一個小遊戲Code，利用它與lab5的抓捕三軸加速器的code結合並美觀

## 成果展示
想不到方法讓網頁上的草履蟲"真的"和手拿的三軸加速器移動，只能藉著翻轉三軸加速器來移動他。在草履蟲要跑超過邊界(螢幕外)時會自動回到中心點。實作時忘記要連到ARM的版子上來操作，所以展示時也是只用電腦直接連接

## code
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>


<p>Midtern Project</p>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>Canvas Test</title>

<!-- 1/3. Include the RGraph libraries -->
<script src="RGraph/libraries/RGraph.common.core.js" >
<!--

//-->
</script>
<script src="RGraph/libraries/RGraph.common.context.js" >
<!--

//-->
</script>
<script src="RGraph/libraries/RGraph.line.js" >
<!--

//-->
</script>
<!--[if IE 8]><script src="../excanvas/excanvas.compressed.js">
<!--

//-->



</script><![endif]-->
</head>
<body>
<section>


<div>
<img id="scream" width="0" height="0" src="55.jpg" alt="The Scream">
</div>

<div>
<img id="water" width="0" height="0" src="water.jpg" alt="The Water">
</div>

<div>
<canvas id="canvas" width="1250" height="650">
This text is displayed if your browser does not support HTML5 Canvas.
</canvas>
</div>

<script type="text/javascript">
var canvas;
var ctx;
var dx = 5;
var dy = 5;
var x = 625;
var y = 325;
var WIDTH = 1250;
var HEIGHT = 650;

var batch=30;
var samples=batch;
var timecycle=0;
var requestCounter = 0;
var interval = 0;
var nodata = 0;
var serverAddressBase = "xdata.";
var serverAddress = "xdata.0"; //default file to get from server
d1 = [];
d2 = [];
d3 = [];
    
 // Pre-pad the arrays with # of samples null values
for (var i=0; i< samples; ++i) {
        d1.push(null);
        d2.push(null);
        d3.push(null);
    }

var xmlHttp = createXmlHttpRequestObject();


    // creates XMLHttpRequest Instance
function createXmlHttpRequestObject(){

      // will store XMLHttpRequest object
      // at here
	var xmlHttp;

      // works all exceprt IE6 and older  
	try
      {
      
	// try to create XMLHttpRequest object
	xmlHttp = new XMLHttpRequest();    
      }
      catch(e)
      {
	// assume IE 6 or older
	try
	{
	  xmlHttp = new ActiveXObject("Microsoft.XMLHTTP");
	}
	catch(e){ }
      }
      
      // return object or display error
      if (!xmlHttp)
	alert("Error creating the XMLHttpRequest Object");
      else
	return xmlHttp;
    }

    function GetJsonData()
    {
      //debug
      //myDiv = document.getElementById("myDivElement"); 
      //myDiv.innerHTML += "Getting Json Data<br>"; 
      nodata=0;

      if(xmlHttp)
      {
	try
	{
	  xmlHttp.open("Get", serverAddress, false);
	  //xmlHttp.onreadystatechange = handleRequestStateChange; //We use synchronous data transfer, so we don't need this here
	  xmlHttp.send(null);
	  try{
		  handleJsonData();
	  }
	  catch(err){
	     if(err=="no data"){
	          //alert('Waiting '+serverAddressBase+requestCounter);
		  //setTimeout(GetJsonData,10); //Try again 10ms later
		  nodata=1; //record status
	     }
	  }
	}
	catch(e)
	{
	  alert("Can't connect to server\n" + e.toString());
	}
      }
    }

    function handleRequestStateChange()
    {
      if (xmlHttp.readyState == 4)
      {
	if(xmlHttp.status == 200|| xmlHttp.status == 0)
	    {
	      try
	      {
		handleJsonData();
	      }
	      catch(e)
	      {
		alert("Error reading the response: " + e.toString());
	      }
	    }
	    else
	    {
	      alert("Problem retrieving data:\n" + xmlHttp.statusText);
	    }
      
      
      }
      
    }

    function handleJsonData()
    {
      var result = xmlHttp.responseText;
      if(result==''){
        //alert('No data from xmlhttprequest object!');
	throw "no data";
      }
      else{
	      try{
		      var jobject = eval("(" + result + ")");
		      var i=0;
		      if(jobject.time>timecycle){
			      timecycle=jobject.time;
			      if(jobject.xarray.length==0){
				throw "no data";
			      }
			      else{
				      for (i=0;i<jobject.xarray.length;i++)
				      {
					  //debug
					  //myDiv.innerHTML += jobject.xarray[i][0] + ", " + jobject.xarray[i][1] + "<br>" ;
					  d1[i]=jobject.xarray[i][0];
					  d2[i]=jobject.xarray[i][1];
					  d3[i]=jobject.xarray[i][2];
					  /*
					  d1.push(jobject.xarray[i][0]); 
					  d2.push(jobject.xarray[i][1]); 
					  d3.push(jobject.xarray[i][2]);
					  */
				      }
			      }
		      }
		      else{
			//Do nothing
		      }
	      }
	      catch(e){
		//Retry; ignore all json errors
	      }
      }
    }



function circle(x,y,r) {
ctx.beginPath();
ctx.arc(x, y, r, 0, Math.PI*2, true);
ctx.fill();
}

function rect(x,y,w,h) {
ctx.beginPath();
ctx.rect(x,y,w,h);
ctx.closePath();
ctx.fill();
ctx.stroke();
}

function clear() {
ctx.clearRect(0, 0, WIDTH, HEIGHT);
}

function init() {
canvas = document.getElementById("canvas");
ctx = canvas.getContext("2d");
return setInterval(draw, 10);
}

function ant(){
var img=document.getElementById("scream");
ctx.drawImage(img,x,y,45,90);
}

function ocean(){
var img2=document.getElementById("water");
ctx.drawImage(img2,0,0,1300,1000);
}

function draw() {

clear();
ctx.fillStyle = "white";
ctx.strokeStyle = "blue";

ctx.fillStyle = "blue";
ocean();

//circle(x, y, 10);
ant();
}
function move(){
	GetJsonData();
	var ddx=d2[0]*0.003;
	var ddy=d1[0]*0.003;

	if (ddx>0 && ddy>0){
		x+=(ddx*ddx*0.5);
		y+=(ddy*ddy*0.5);
	}
	else if (ddx>0 && ddy<0){
		x+=(ddx*ddx*0.5);
		y-=(ddy*ddy*0.5);
	}
	else if (ddx<0 && ddy>0){
		x-=(ddx*ddx*0.5);
		y+=(ddy*ddy*0.5);
	}
	else if (ddx<0 && ddy<0){
		x-=(ddx*ddx*0.5);
		y-=(ddy*ddy*0.5);
	}

	if (y<0 || y>HEIGHT || x<0 || x>WIDTH){
		x=625;
		y=325;
	}


}



init();
setInterval("move()",50);
//move();


//x=0
//setTimeout("document.writeln("x++")",50);
//window.addEventListener('keydown',doKeyDown,true);
</script>
</section>
</body>
</html>