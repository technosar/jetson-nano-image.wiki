<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link rel="shortcut icon" href="https://pythops.com/theme/images/favicon.ico">

    <meta name="copyright" content="Copyright (c) 2019-2021 pythops">
    <meta name="author" content="Badr BADRI">
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <meta name="p:domain_verify" content="a63431615dd5497151d6de4e4d1afbff">

    <title>Create your own image for jetson nano board</title>

    <meta property="og:title" content="Create your own image for jetson nano board">
    <meta property="og:description" content="Learn how to create your own ubuntu based image for jetson nano from scratch.">
    <meta property="og:image" content="https://pythops.com/images/create-your-own-image-for-jetson-nano-board/jetson-ubuntu.png">
    <meta name="image" property="og:image" content="https://pythops.com/images/create-your-own-image-for-jetson-nano-board/jetson-ubuntu.png">
    <meta property="og:url" content="https://pythops.com/">
    <meta name="description" content="Learn how to create your own ubuntu based image for jetson nano from scratch.">

    <meta name="twitter:title" content="Create your own image for jetson nano board">
    <meta name="twitter:description" content="Learn how to create your own ubuntu based image for jetson nano from scratch.">
    <meta name="twitter:image" content="https://pythops.com/images/create-your-own-image-for-jetson-nano-board/jetson-ubuntu.png">

    <meta property="og:site_name" content="pythops">
    <meta property="og:type" content="article">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:site" content="@pythops">
    <meta name="twitter:creator" content="@pythops">

    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css?family=Gruppo" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css?family=Roboto&display=swap" rel="stylesheet">

    <!-- Bootstrap -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-eOJMYsd53ii+scO/bJGFsiCZc+5NDVN2yr8+0RDqr0Ql0h+rP48ckxlpbzKgwra6" crossorigin="anonymous">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta3/dist/js/bootstrap.bundle.min.js" integrity="sha384-JEW9xMcG8R+pH31jmWH6WWP0WintQrMb4s7ZOdauHnUtxwoG2vI5DkLtS3qm9Ekf" crossorigin="anonymous"></script>

    <!-- Icons -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.3.0/font/bootstrap-icons.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.1/css/all.min.css" integrity="sha512-+4zCK9k+qNFUR5X+cKL9EIR+ZOhtIloNl9GIKS57V1MyNsYpYcUrUeQc9vNfzsWfV28IaLL3i96P9sdNyeRssA==" crossorigin="anonymous">

    <!-- CSS -->
    <link rel="stylesheet" href="https://pythops.com/theme/css/main.css">

    <!-- Highlight.js -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@10.5.0/build/styles/solarized-dark.min.css">
    <script src="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@10.5.0/build/highlight.min.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@10.5.0/build/languages/yaml.min.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@10.5.0/build/languages/python.min.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/highlightjs/cdn-release@10.5.0/build/languages/bash.min.js"></script>
    <script>
      hljs.initHighlightingOnLoad();
    </script>

  <script async src="https://www.googletagmanager.com/gtag/js?id=UA-152886622-1"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());

    gtag('config', 'UA-152886622-1');
  </script>
  </head>

  <body class="d-flex flex-column" style="background-color: #f6f6f6; font-family: 'Roboto', sans-serif">
<div class="d-flex align-items-center justify-content-center p-3" style="height: 200px; background-color: #1e415e; transform: rotate(0)">
  <h1 class="display-2 py-5" style="color: #ffdd53; font-family: 'Gruppo', cursive">PythOps</h1>
  <a href="/index.html" class="stretched-link hidden"></a>
</div>

<div style="background-color: #3573a7">
  <div class="container">
    <nav class="navbar navbar-expand-lg navbar-dark">
      <button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse justify-content-between" id="navbarSupportedContent">
        <ul class="navbar-nav">
          <li class="nav-item">
	    <a class="nav-link text-light" href="/index.html"> Home </a>
          </li>
          <li class="nav-item dropdown">
            <a class="nav-link dropdown-toggle text-light" href="#" id="navbarDropdown" role="button" data-bs-toggle="dropdown" aria-haspopup="true" aria-expanded="false"> Topics </a>
            <div class="dropdown-menu border-dark rounded-0 mt-2" aria-labelledby="navbarDropdown" style="background-color: #1e415e; padding: 0rem">
              <a class="dropdown-item text-light" href="https://pythops.com/tag/machine-learning.html">Machine Learning</a>
              <a class="dropdown-item text-light" href="https://pythops.com/tag/devops.html">DevOps</a>
              <a class="dropdown-item text-light" href="https://pythops.com/tag/python.html">Python</a>
              <a class="dropdown-item text-light" href="https://pythops.com/tag/linux.html">Linux</a>
            </div>
          </li>
        </ul>
        <span class="nav-item align-self-lg-end my-auto">
	  <a class="nav-link text-light px-0" href="https://pythops.com/about.html" style="margin-bottom: 0rem"> About Me </a>
        </span>
      </div>
    </nav>
  </div>
</div>
  <div class="container my-5">
    <div class="col-sm-10 mx-auto">
      <h1 class="text-center display-4 mb-5">Create your own image for jetson nano board</h1>
      <div class="d-flex justify-content-end">
        <p class="text-muted font-italic">
          <small> Last update: 30 January 2021 </small>
        </p>
      </div>
      <p class="text-break text-justify mb-5"><h2>Introduction</h2>
<p>This article will guide you step by step to create a minimalist Ubuntu based image for your NVIDIA Jetson nano board that best suits your project.</p>
<h2>Why would you build an image from scratch instead of using the official one ?</h2>
<p>First, for fun. It's always interesting to build stuff from scratch as you always learn something in the process. Second, the official image is large in size (over 5GB 😱 ) and it's filled with lot of unnecessary preinstalled packages (ubuntu-desktop,  browser ...) that takes lot of disk space and memory.
So, let's create a clean and minimalist image.</p>
<h2>Download the scripts</h2>
<p>Before starting, let's first clone the repository where I put all the needed scripts.</p>
<div class="highlight"><pre><span></span><code>$ git clone https://github.com/pythops/jetson-nano-image
$ <span class="nb">cd</span> jetson-nano-image
</code></pre></div>

<h2>Create a rootfs</h2>
<p>We're gonna use the script <code>create-rootfs.sh</code> to create a basic rootfs.
First, we define the location where we want to build it. This is done by defining the environment variable <code>$JETSON_ROOTFS_DIR</code>. The path will be created if it does not exit.</p>
<div class="highlight"><pre><span></span><code>$ <span class="nb">export</span> <span class="nv">JETSON_ROOTFS_DIR</span><span class="o">=</span>/path/to/rootfs
</code></pre></div>

<p>Then we build the rootfs by running the following command</p>
<div class="highlight"><pre><span></span><code>$ sudo -E ./create-rootfs.sh
ROOTFS_DIR: ~/jetson-rootfs
Installing the dependencies...  <span class="o">[</span>OK<span class="o">]</span>
Creating rootfs directory...    <span class="o">[</span>OK<span class="o">]</span>
Downloading the base image...   <span class="o">[</span>OK<span class="o">]</span>
Run debootstrap first stage...  <span class="o">[</span>OK<span class="o">]</span>
Run debootstrap second stage... <span class="o">[</span>OK<span class="o">]</span>
Success!
</code></pre></div>

<p class="text-muted">
<i class="fas fa-info-circle"></i> -E option for sudo preserve the environment variables
</p>

<h2>Customize</h2>
<p>Now that we have a basic rootfs, we're gonna customize it using one of my favorite tool ever: <code>Ansible</code>.
For this step you need to have Ansible installed in your workstation. if it's not the case, just run this command and you're ready to go</p>
<div class="highlight"><pre><span></span><code>$ pip install --user ansible
</code></pre></div>

<p>This Ansible role is going to do 3 things:
* Install some basic tools (ssh, systemd, sudo ...)
* Setup basic configurations (locales, network ...)
* Add new user: pythops</p>
<p>You can run the playbook as follows</p>
<div class="highlight"><pre><span></span><code>$ <span class="nb">cd</span> ansible
$ sudo -E <span class="k">$(</span>which ansible-playbook<span class="k">)</span> jetson.yaml
</code></pre></div>

<p>Feel free to adapt this role to your needs.</p>
<h2>Create the image</h2>
<p>Now that we customized the rootfs, we're gonna use the script <code>create-image.sh</code> to create our final image.
We need to define a build directory using the environment variable <code>$JETSON_BUILD_DIR</code>. This path will be created if it does not exist.</p>
<div class="highlight"><pre><span></span><code>$ <span class="nb">export</span> <span class="nv">JETSON_BUILD_DIR</span><span class="o">=</span>/path/to/build_dir
</code></pre></div>

<p>Then we build the image as follows</p>
<div class="highlight"><pre><span></span><code>$ sudo -E ./create-image.sh
</code></pre></div>

<p>If all goes well, you'll get this message at the end</p>
<div class="highlight"><pre><span></span><code>Image created successfully
Image location: /path/to/jetson.img
</code></pre></div>

<h2>Flash on the sdcard</h2>
<p>Finally we're gonna flash the image on the sdcard using the script <code>flash-image.sh</code>.</p>
<p>Insert your sdcard and run this command</p>
<div class="highlight"><pre><span></span><code>$ sudo ./flash-image.sh /path/to/jetson.img /dev/mmcblk0
.
.
.
Success !
Your sdcard is ready !
</code></pre></div>

<p class="text-muted">
<i class="fas fa-exclamation-triangle"></i> the sdcard path /dev/mmcblk0 may be different in your system.
</p>
<p>This script will automatically resize the root partition to occupy all the available space in the sdcard.</p>
<p>Congratulations  🎉  Now you can boot your board with the new image !</p>
<h2>Nvidia Libraries</h2>
<p>You can install Nvidia libraries using <code>apt</code></p>
<div class="highlight"><pre><span></span><code>$ sudo apt install -y cuda-toolkit-10-2 libcudnn8 libcudnn8-dev
</code></pre></div>

<h2>Result</h2>
<p>With the new image only 200MB of RAM is used, which leaves you with 3.8 GB for your projects !</p>
<p><img src="/images/create-your-own-image-for-jetson-nano-board/jetson-htop.png"  class="img-fluid"></p></p>
<div class="d-flex justify-conent-start border-top mt-5 py-5">
   <img src="https://pythops.com/theme/images/me.jpeg" style="width:100px;">
   <div class="d-flex flex-column justify-content-around">
   <a href="https://twitter.com/pythops" class="mx-3 text-decoration-none" target="_blank">
     <i class="icon fab fa-twitter" style="color: #828282; font-size: 1em"></i>
     &nbsp; pythops
   </a>
   <a href="https://github.com/pythops" class="mx-3 text-decoration-none" target="_blank">
     <i class="icon fab fa-github" style="color: #828282; font-size: 1em"></i>
     &nbsp; pythops
   </a>
   </div>
</div>    </div>
  </div>

   </body>
</html>