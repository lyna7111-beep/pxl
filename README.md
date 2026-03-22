[1.html](https://github.com/user-attachments/files/26164181/1.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;[script.js](https://github.com/user-attachments/files/26164203/script.js)
[script 복사본.js](https://github.com/user-attachments/files/26164202/script.js)
[21.html](https://github.com/user-attachments/files/26164201/21.html)
[20.html](https://github.com/user-attachments/files/26164200/20.html)
[19.html](https://github.com/user-attachments/files/26164199/19.html)
[18.html](https://github.com/user-attachments/files/26164198/18.html)
[17.html](https://github.com/user-attachments/files/26164197/17.html)
[16.html](https://github.com/user-attachments/files/26164196/16.html)
[15.html](https://github.com/user-attachments/files/26164195/15.html)
[14.html](https://github.com/user-attachments/files/26164194/14.html)
[13.html](https://github.com/user-attachments/files/26164193/13.html)
[12.html](https://github.com/user-attachments/files/26164192/12.html)
[11.html](https://github.com/user-attachments/files/26164191/11.html)
[10.html](https://github.com/user-attachments/files/26164190/10.html)
[9.html](https://github.com/user-attachments/files/26164189/9.html)
[8.html](https://github.com/user-attachments/files/26164188/8.html)
[7.html](https://github.com/user-attachments/files/26164187/7.html)
[6.html](https://github.com/user-attachments/files/26164186/6.html)
[5.html](https://github.com/user-attachments/files/26164185/5.html)
[4.html](https://github.com/user-attachments/files/26164184/4.html)
[3.html](https://github.com/user-attachments/files/26164183/3.html)
[2.html](https://github.com/user-attachments/files/26164182/2.html)

  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;
}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}

/* 버튼 위치 */
.hotspot{
  position:absolute;
  left:74%;
  top:55%;
  transform:translate(-50%, -50%);
}

/* 버튼 이미지 */
.hotspot img{
  width:93.5%;   /* 400px 기준 → 배경 5377px */
  height:auto;

  transition:transform 0.25s cubic-bezier(0.34,1.56,0.64,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.08);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="background.jpg" class="bg">

  <!-- 인터랙티브 버튼 -->
  <a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/2.html" class="hotspot">
    <img src="computer.png">
  </a>

</div>

</body>
</html>


<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="hello world.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/3.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;

}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;

}

/* 버튼 위치 */
.hotspot{
  position:absolute;
  left:-2%;
  top:-6%;
  transform:translate(0%, 0%);
  display:inline-block;
  pointer-events:none;

}

/* 버튼 이미지 */
.hotspot img{
  width:51%;   /* 400px 기준 → 배경 5377px */
  height:auto;
  display:block;
  pointer-events:auto;

  transition:transform 0.25s cubic-bezier(0.34,1.56,0.24,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.07);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="what.jpeg" class="bg">

  <!-- 인터랙티브 버튼 -->
  <a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/4.html" class="hotspot">
    <img src="whatsthat.png">
  </a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="what's that audio.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/5.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;
}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}

/* 버튼 위치 */
.hotspot{
  position:absolute;
  left:58%;
  top:25%;
  transform:translate(0%, 0%);
  display:inline-block;
  pointer-events:none;
}

/* 버튼 이미지 */
.hotspot img{
  width:112%;   /* 400px 기준 → 배경 5377px */
  height:auto;
  display:block;
  pointer-events:auto;

  transition:transform 0.25s cubic-bezier(0.34,1.56,0.64,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.08);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="what.jpeg" class="bg">

  <!-- 인터랙티브 버튼 -->
  <a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/6.html" class="hotspot">
    <img src="some o.png">
  </a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="SOMEONEHEARME.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/7.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;

}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;

}

/* 버튼 위치 */
.hotspot{
  position:absolute;
  left:-2%;
  top:-6%;
  transform:translate(0%, 0%);
  display:inline-block;
  pointer-events:none;

}

/* 버튼 이미지 */
.hotspot img{
  width:51%;   /* 400px 기준 → 배경 5377px */
  height:auto;
  display:block;
  pointer-events:auto;

  transition:transform 0.25s cubic-bezier(0.34,1.56,0.24,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.07);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="what.jpeg" class="bg">

  <!-- 인터랙티브 버튼 -->
  <a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/8.html" class="hotspot">
    <img src="whatsthat.png">
  </a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="are you talking audio.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/9.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="never seen audio.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/10.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;
}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(0%,0%);
display:inline-block;
width:440px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:270%;
height:auto;
display:block;


  transition:transform 0.25s cubic-bezier(0.34,1.56,0.64,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.08);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="cm.jpeg" class="bg">

  <!-- 인터랙티브 버튼 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/11.html" class="hotspot" style="left:18%; top:-1%;">
<img src="ccm.png">
</a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="character question.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/12.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="yes.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/13.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="Y.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/14.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="barely.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/15.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;
}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(0%,0%);
display:inline-block;
width:440px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:270%;
height:auto;
display:block;


  transition:transform 0.25s cubic-bezier(0.34,1.56,0.64,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.08);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="cm.jpeg" class="bg">

  <!-- 인터랙티브 버튼 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/16.html" class="hotspot" style="left:18%; top:-1%;">
<img src="ccm.png">
</a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="who m i n r u.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/17.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;
}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(0%,0%);
display:inline-block;

}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:105%;
height:auto;
display:block;


  transition:transform 0.25s cubic-bezier(0.34,1.56,0.64,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.08);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="sm.jpeg" class="bg">

  <!-- 인터랙티브 버튼 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/18.html" class="hotspot" style="left:-1%; top:-10%;">
<img src="yes.png">
</a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="wish.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/19.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Interactive Scene</title>

<style>

/* 기본 설정 */
html, body{
  margin:0;
  width:100%;
  height:100%;
}

/* 전체 씬 */
.scene{
  position:relative;
  width:100vw;
  height:100vh;
  overflow:hidden;
}

/* 배경 이미지 */
.scene img.bg{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}

/* 버튼 위치 */
.hotspot{
  position:absolute;
  left:74%;
  top:55%;
  transform:translate(-50%, -50%);
}

/* 버튼 이미지 */
.hotspot img{
  width:93.5%;   /* 400px 기준 → 배경 5377px */
  height:auto;

  transition:transform 0.25s cubic-bezier(0.34,1.56,0.64,1);
}

/* 마우스 근처 반응 */
.hotspot:hover img{
  transform:scale(1.08);
}

</style>
</head>

<body>

<div class="scene">

  <!-- 배경 -->
  <img src="background.jpg" class="bg">

  <!-- 인터랙티브 버튼 -->
  <a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/20.htmll" class="hotspot">
    <img src="computer.png">
  </a>

</div>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="still.mp4" type="video/mp4">
</video>




<!-- 버튼1 -->
<a href="file:///Users/choeamin/Desktop/작업/hello%20world!/ordinateurparle-html%203/21.html" class="hotspot" style="left:80%; top:74%;">
<img src="e.png">
</a>

<!-- 버튼2 -->
<div class="hotspot1" style="left:76%; top:79%;">
<img src="m.png">
</div>

<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>






<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>scene</title>

<style>

html,body{
margin:0;
width:100%;
height:100%;
overflow:hidden;
}

/* 씬 */
.scene{
position:relative;
width:100vw;
height:100vh;
}

/* 배경 영상 */
.bg-video{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
object-fit:cover;
}

/* 버튼 위치 */
.hotspot{
position:absolute;
transform:translate(80%,80%);
display:inline-block;
width:140px
}

/* 버튼 이미지 크기 통일 */
.hotspot img{
width:100%;
height:auto;
display:block;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

/* 버튼2 위치 */
.hotspot1{
position:absolute;
transform:translate(80%,80%);
}

/* 버튼 이미지 크기 통일 */
.hotspot1 img{
width:37%;
height:auto;

opacity:0;

transition:
transform .25s cubic-bezier(.34,1.56,.64,1),
opacity .6s;
}

 /* 등장 */
.show img{
opacity:1;
}


/* hover */
.hotspot:hover img{
transform:scale(1.08);
}

.hotspot1{
pointer-events:none;
}



</style>
</head>

<body>

<div id="playBtn" style="position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); z-index:1000; cursor:pointer;">
    <img src="m.png"  style="width:80px;"> 
</div>

<div class="scene">
<video class="bg-video" autoplay muted playsinline id="bgVideo">
<source src="want.mp4" type="video/mp4">
</video>





<script>
const video = document.getElementById("bgVideo");
const audio = document.getElementById("bgm");
const playBtn = document.getElementById("playBtn");

document.getElementById("playBtn").addEventListener("click", function() {
    this.style.display = "none";
});

playBtn.addEventListener('click', () => {
    // 1. 비디오와 오디오 동시 재생
    video.play();
    audio.play();

    // 2. 클릭 후 버튼 숨기기
    playBtn.style.display = "none";
});

// 기존 코드: 영상이 끝나면 버튼들이 나타나게 함
video.onended = function(){
    document.querySelectorAll(".hotspot, .hotspot1").forEach(btn => {
        btn.classList.add("show");
    });
};

</script>

</body>
</html>
{\rtf1\ansi\ansicpg1252\cocoartf2867
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 ArialMT;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww12240\viewh15580\viewkind1
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 \{\\rtf1\\ansi\\ansicpg1252\\cocoartf2822\
\\cocoatextscaling0\\cocoaplatform0\{\\fonttbl\\f0\\fswiss\\fcharset0 ArialMT;\\f1\\fnil\\fcharset129 AppleSDGothicNeo-Regular;\}\
\{\\colortbl;\\red255\\green255\\blue255;\}\
\{\\*\\expandedcolortbl;;\}\
\\paperw11900\\paperh16840\\margl1440\\margr1440\\vieww12200\\viewh15800\\viewkind1\
\\pard\\tx720\\tx1440\\tx2160\\tx2880\\tx3600\\tx4320\\tx5040\\tx5760\\tx6480\\tx7200\\tx7920\\tx8640\\pardirnatural\\partightenfactor0\
\
\\f0\\fs24 \\cf0 const hotspots = document.querySelectorAll('.hotspot');\\\
\\\
hotspots.forEach(h => \\\{\\\
  const x = h.dataset.x;\\\
  const y = h.dataset.y;\\\
\\\
  // CSS \
\\f1 \\'ba\\'af\\'bc\\'f6\\'b7\\'ce\
\\f0  \
\\f1 \\'c1\\'c2\\'c7\\'a5\
\\f0  \
\\f1 \\'c0\\'fc\\'b4\\'de\
\\f0 \\\
  h.style.setProperty('--x', x);\\\
  h.style.setProperty('--y', y);\\\
\\\
  const img = h.querySelector('img');\\\
\\\
  window.addEventListener('mousemove', e => \\\{\\\
    const rect = h.getBoundingClientRect();\\\
    const hx = rect.left + rect.width / 2;\\\
    const hy = rect.top + rect.height / 2;\\\
\\\
    const dx = e.clientX - hx;\\\
    const dy = e.clientY - hy;\\\
    const dist = Math.sqrt(dx * dx + dy * dy);\\\
\\\
    const maxDist = 200;   // \
\\f1 \\'b9\\'dd\\'c0\\'c0\
\\f0  \
\\f1 \\'b9\\'fc\\'c0\\'a7\
\\f0 (px)\\\
    const scale = Math.max(1, 1.4 - dist / maxDist);\\\
\\\
    img.style.transform = `scale($\\\{scale\\\})`;\\\
  \\\});\\\
\\\});\\\
\}}
const hotspots = document.querySelectorAll('.hotspot');

hotspots.forEach(h => {
  const x = h.dataset.x;
  const y = h.dataset.y;

  // CSS 변수로 좌표 전달
  h.style.setProperty('--x', x);
  h.style.setProperty('--y', y);

  const img = h.querySelector('img');

  window.addEventListener('mousemove', e => {
    const rect = h.getBoundingClientRect();
    const hx = rect.left + rect.width / 2;
    const hy = rect.top + rect.height / 2;

    const dx = e.clientX - hx;
    const dy = e.clientY - hy;
    const dist = Math.sqrt(dx * dx + dy * dy);

    const maxDist = 200;   // 반응 범위(px)
    const scale = Math.max(1, 1.4 - dist / maxDist);

    img.style.transform = `scale(${scale})`;
  });
});
