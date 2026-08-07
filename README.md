<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Mission Astronaut: The Complete Flight Plan</title>

<style>

*{
    box-sizing:border-box;
    font-family:"Segoe UI",Arial,sans-serif;
}

body{
    margin:0;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:20px;
    color:white;
    background:
    radial-gradient(circle at top,#1b4d89,#020617 60%);
    overflow-x:hidden;
}

/* Stars */
body::before{
    content:"";
    position:fixed;
    inset:0;
    background-image:
    radial-gradient(white 1px,transparent 1px),
    radial-gradient(white 1px,transparent 1px);
    background-size:80px 80px,120px 120px;
    background-position:0 0,40px 40px;
    opacity:.3;
}


.container{

    position:relative;
    width:100%;
    max-width:700px;

}


.card{

    background:rgba(255,255,255,.1);
    backdrop-filter:blur(15px);
    border-radius:25px;
    padding:35px;
    box-shadow:0 0 40px rgba(0,170,255,.4);

}


h1{

text-align:center;
font-size:35px;

}


.subtitle{

text-align:center;
color:#bde8ff;
margin-bottom:30px;

}


label{

display:block;
margin-top:18px;
font-weight:bold;

}


input,select,textarea{

width:100%;
padding:14px;
margin-top:8px;
border-radius:12px;
border:none;
font-size:16px;

}


textarea{

height:120px;

}


/* Star Rating */

.stars{

display:flex;
flex-direction:row-reverse;
justify-content:flex-end;
margin-top:10px;

}


.stars input{

display:none;

}


.stars label{

font-size:40px;
color:#777;
cursor:pointer;

}


.stars input:checked ~ label,
.stars label:hover,
.stars label:hover ~ label{

color:#ffd700;

}


button{

width:100%;
margin-top:30px;
padding:15px;

background:#00aaff;
color:white;

border:none;
border-radius:15px;

font-size:20px;
cursor:pointer;

}


button:hover{

background:#0088cc;

}


.rocket{

text-align:center;
font-size:60px;

}


</style>

</head>


<body>


<div class="container">

<div class="card">


<div class="rocket">🚀</div>


<h1>
Mission Astronaut
</h1>


<div class="subtitle">
The Complete Flight Plan<br>
Career Mela Feedback Portal
</div>



<form id="feedbackForm">


<label>
Parent's Name
</label>

<input 
type="text"
id="parentName"
required>



<label>
Student's Name
</label>

<input 
type="text"
id="studentName"
required>



<label>
Class & Section
</label>

<input 
type="text"
id="classSection"
placeholder="Example: 8-A"
required>




<label>
How was your experience?
</label>


<div class="stars">


<input type="radio" id="5" name="rating" value="5 Stars" checked>
<label for="5">★</label>


<input type="radio" id="4" name="rating" value="4 Stars">
<label for="4">★</label>


<input type="radio" id="3" name="rating" value="3 Stars">
<label for="3">★</label>


<input type="radio" id="2" name="rating" value="2 Stars">
<label for="2">★</label>


<input type="radio" id="1" name="rating" value="1 Star">
<label for="1">★</label>


</div>




<label>
How informative was our presentation?
</label>


<select id="informative">


<option>
Very Informative
</option>

<option>
Informative
</option>

<option>
Somewhat Informative
</option>

<option>
Needs Improvement
</option>


</select>





<label>
Suggestions / Comments
</label>


<textarea id="suggestions"
placeholder="Write your feedback here...">
</textarea>




<button type="submit">
🚀 Submit Feedback
</button>


</form>


</div>

</div>




<script>


const scriptURL = 
"https://script.google.com/macros/s/AKfycbzYWxgUY4o_L80WKQEIbyMn7ySFf6XttWLVIAC2IxlRE-u1BeuAbCKDCohfpVsERw2S9g/exec";



document
.getElementById("feedbackForm")
.addEventListener("submit", async function(e){


e.preventDefault();



let feedback = {


parentName:
document.getElementById("parentName").value,


studentName:
document.getElementById("studentName").value,


classSection:
document.getElementById("classSection").value,


experience:
document.querySelector(
'input[name="rating"]:checked'
).value,


informative:
document.getElementById("informative").value,


suggestions:
document.getElementById("suggestions").value


};




try{


await fetch(scriptURL,{

method:"POST",

mode:"no-cors",

body:JSON.stringify(feedback)

});



document.body.innerHTML = `

<div style="
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:#020617;
color:white;
font-family:Arial;
text-align:center;
">

<div>

<h1>🚀 Thank You!</h1>

<h2>Your feedback has been received.</h2>

<p>
Mission data successfully transmitted 🌌
</p>

</div>

</div>

`;



}

catch(error){


alert(
"Submission failed. Please try again."
);


console.log(error);


}


});


</script>


</body>

</html>
