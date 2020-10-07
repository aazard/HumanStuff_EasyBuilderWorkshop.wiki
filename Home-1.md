<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="en-gb" xml:lang="en-gb">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <title>[GUIDE] Working with textures (images) for games. - SCS Software</title>
  <style>
    code{white-space: pre-wrap;}
    span.smallcaps{font-variant: small-caps;}
    span.underline{text-decoration: underline;}
    div.column{display: inline-block; vertical-align: top; width: 50%;}
    div.hanging-indent{margin-left: 1.5em; text-indent: -1.5em;}
    ul.task-list{list-style: none;}
    .display.math{display: block; text-align: center; margin: 0.5rem auto;}
  </style>
  <!--[if lt IE 9]>
    <script src="//cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.3/html5shiv-printshiv.min.js"></script>
  <![endif]-->
</head>
<body>
<header id="title-block-header">
<h1 class="title">[GUIDE] Working with textures (images) for games. - SCS Software</h1>
</header>
<div id="header-subsilver">
<span id="top" class="top-anchor"></span>
<div class="headerbar" role="banner">
<div class="inner">
<div id="site-description" class="site-description">
<a href="./index.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738" id="logo" class="logo" title="Board index"><span class="site_logo"></span></a>
<h1 id="scs-software">SCS Software</h1>
<p>message board</p>
<p><a href="#start_here">Skip to content</a></p>
</div>
<div id="search-box" class="search-box search-header" role="search">
<em></em><span class="sr-only">Search</span>
<a href="./search.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-search-end" title="Advanced search"><em></em><span class="sr-only">Advanced search</span></a>
</div>
</div>
</div>
</div>
<div id="wrap" class="wrap">
<div id="page-header">
<div class="navbar-top" role="navigation">
<div class="inner">
<ul>
<li><span id="quick-links"><a href="#" class="dropdown-trigger"><em></em><span>Quick links</span></a></span>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<ul>
<li></li>
<li><a href="./search.php?search_id=unanswered&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span>Unanswered topics</span></a></li>
<li><a href="./search.php?search_id=active_topics&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span>Active topics</span></a></li>
<li></li>
<li><a href="./search.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span>Search</span></a></li>
<li></li>
</ul>
</div></li>
<li><a href="/help/faq?sid=44d2fad6d1d4c993fe7d35a9e2e3a738" title="Frequently Asked Questions"><em></em><span>FAQ</span></a></li>
<li><a href="./ucp.php?mode=login&amp;redirect=viewtopic.php%3Ft%3D203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" title="Login"><em></em><span>Login</span></a></li>
<li><a href="./ucp.php?mode=register&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span>Register</span></a></li>
</ul>
</div>
</div>
<div class="navbar" role="navigation">
<div class="inner">
<ul>
<li><span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope=""><a href="./index.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span itemprop="title">Board index</span></a></span> <span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope="" data-forum-id="3"><a href="./viewforum.php?f=3&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><span itemprop="title">Euro Truck Simulator 2</span></a></span> <span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope="" data-forum-id="24"><a href="./viewforum.php?f=24&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><span itemprop="title">Mods</span></a></span> <span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope="" data-forum-id="172"><a href="./viewforum.php?f=172&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><span itemprop="title">Modding Guides</span></a></span></li>
<li><a href="./search.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738" title="View the advanced search options"><em></em><span class="sr-only">Search</span></a></li>
</ul>
</div>
</div>
<div class="navbar-top-link">
<div class="inner">
<ul>
<li><a href="./search.php?search_id=unanswered&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">Unanswered topics</a></li>
<li><a href="./search.php?search_id=active_topics&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">Active topics</a></li>
</ul>
</div>
</div>
</div>
<span id="start_here" class="anchor"></span>
<div id="page-body" class="page-body" role="main">
<div id="phpbb_announcement" style="background-color:#2C353F">
<a href="/boardannouncements/close?hash=2919d707&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="close clearfix" title="Close announcement"></a>
<div>
<span style="color:#D2D4D5">Western Star® 49X is out now for free in American Truck Simulator. Read about it <a href="https://blog.scssoft.com/2020/09/the-western-star-49x-is-now-available.html" class="postlink">here</a>.</span>
</div>
</div>
<h2 class="topic-title" id="guide-working-with-textures-images-for-games."><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">[GUIDE] Working with textures (images) for games.</a></h2>
<div class="action-bar bar-top">
<a href="./posting.php?mode=reply&amp;f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button" title="Post a reply"><span>Post Reply</span> <em></em></a>
<div class="dropdown-container dropdown-button-control topic-tools">
<span class="button button-secondary dropdown-trigger dropdown-select" title="Topic tools"> <em></em> <span class="caret"><em></em></span> </span>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<ul>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;view=print" title="Print view"><em></em><span>Print view</span></a></li>
</ul>
</div>
</div>
<div class="search-box" role="search">
<em></em><span class="sr-only">Search</span>
<a href="./search.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-search-end" title="Advanced search"><em></em><span class="sr-only">Advanced search</span></a>
</div>
<div class="pagination">
39 posts
<ul>
<li><span>1</span></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=10" class="button">2</a></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=20" class="button">3</a></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=30" class="button">4</a></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=10" class="button button-icon-only"><em></em><span class="sr-only">Next</span></a></li>
</ul>
</div>
</div>
<div class="panel">
<div class="inner">
<section id="helpful" class="poll-title content">
<h2 class="poll-title">Helpful?</h2>
<dl>
<dt>Yes</dt>
<dd><div class="pollbar5" style="width:100%;">
84
</div>
</dd>
<dd>99%
</dd>
</dl>
<dl>
<dt>No</dt>
<dd><div class="pollbar1" style="width:1%;">
1
</div>
</dd>
<dd>1%
</dd>
</dl>
<dl>
<dt>Other (Comment)</dt>
<dd><div class="pollbar1" style="width:0%;">
0
</div>
</dd>
<dd>No votes
</dd>
</dl>
<dl>
<dt> </dt>
<dd>Total votes: <span class="poll_total_vote_cnt">85</span>
</dd>
</dl>
<div class="vote-submitted hidden">
Your vote has been cast.
</div>
</section>
</div>
</div>
<hr />
<div id="p534846" class="post has-profile bg2">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content534846">
<h3 class="first" id="guide-working-with-textures-images-for-games.-1"><a href="#p534846">[GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=534846&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=534846&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534846">#1</a></span> <a href="./viewtopic.php?p=534846&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534846" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>07 Mar 2016 03:01</p>
<div class="content">
<span style="color:#80BFFF">This thread is intended as a community project thread. That means, all</span> <strong><span style="color:#00BF00">moderators</span></strong> <span style="color:#80BFFF">and</span> <strong><span style="color:#FF0000">admins</span></strong> <span style="color:#80BFFF">are free to edit this and any reserved posts if new information arises from the community.<br />
The thread/post might start off very basic and eventually grow to cover all aspects of the subject.<br />
<br />
This guide requires you to use at least one of the many flavors of image editing software out there. Some image editors are free where others either cost money or require a subscription of some sort.<br />
The guide assumes you are capable of filling in some blanks yourself, as explaining the inner operations of each and every image editor goes beyond the scope of this guide. This is where using GOOGLE really comes in handy.<br />
<br />
Unless you already have an image editing application of choice, here's a few that I (Cadde, in order of preference) recommend:</span><br />

<ol type="1">
<li><strong><span style="color:#BFFF00"><span style="font-size: 150%; line-height: normal">Adobe Photoshop</span></span></strong> (Note, Adobe also has a number of other image editing related applications) <strong><span style="color:#80FF00">Link</span></strong>: <a href="http://www.adobe.com/products/photoshop.html" class="postlink">http://www.adobe.com/products/photoshop.html</a><br />
 
<ul>
<li><span style="font-size: 125%; line-height: normal"><strong><span style="color:#00AABB">Pros</span></strong></span><br />
<span style="color:#40AABB"></span>
<ul>
<li>Comes with most of the professional grade tools you need.</li>
<li>Has a professionally developed user interface, making it easy to find what you are looking for.</li>
<li>Used by a lot of professionals, ensuring there's guides and tutorials for just about anything you want to do.</li>
<li>Has support for a great deal of common file formats as well as the ability to interoperate with all programs in the Adobe CC suite seamlessly.[/color]</li>
</ul>
 <br />
<span style="font-size: 125%; line-height: normal"><strong><span style="color:#FF0000">Cons</span></strong></span><br />
<span style="color:#FF8040"></span>
<ul>
<li><strong>Costs money, quite expensive!</strong></li>
<li>Heavyweight, draws a lot of resources from your computer.</li>
<li>Doesn't have natural support for certain file formats. Not even through plugins and thusly, if you want to open say SVG, EPS or other vector based image formats you need to use another program in the Adobe suite to do so. Further straining your computers resources and slowing down the process of working with said formats.</li>
<li>Windows and OS X only, Linux users must run Wine.</li>
</ul>
[/color]</li>
</ul>
 <br />
 </li>
<li><strong><span style="color:#BFFF00"><span style="font-size: 150%; line-height: normal">GIMP</span></span></strong> (GNU Image Manipulation Program) <strong><span style="color:#80FF00">Link</span></strong>: <a href="https://www.gimp.org/" class="postlink">https://www.gimp.org/</a><br />
 
<ul>
<li><span style="font-size: 125%; line-height: normal"><strong><span style="color:#00AABB">Pros</span></strong></span><br />
<span style="color:#40AABB"></span>
<ul>
<li><strong>FREE!</strong></li>
<li>Open source! (While this might not matter to you, it means that if something is missing or you need something, someone can make that happen through programming)</li>
<li>Has many users, meaning there's a lot of guides and tutorials for it.</li>
<li>Has support for a great deal of common file formats and then some. It even natively supports SVG and EPS!</li>
<li>Lightweight, doesn't require a lot of computer resources.</li>
<li>Works on Windows, Linux and OS X natively.[/color]</li>
</ul>
 <br />
<span style="font-size: 125%; line-height: normal"><strong><span style="color:#FF0000">Cons</span></strong></span><br />
<span style="color:#FF8040"></span>
<ul>
<li>Takes needlessly long to start.</li>
<li>Doesn't have all the features of professional suites.</li>
<li>"Linux style user interface", it's not as simple to work with IMHO and it puts "a little of this here and a little of that there". Confusing, though this can be said about certain functions in professional suites too!</li>
<li>IMHO, GIMP is needlessly complicated when you want to work with transparency and alpha channels.</li>
</ul>
[/color]</li>
</ul>
 <br />
 </li>
<li><strong><span style="color:#BFFF00"><span style="font-size: 150%; line-height: normal">Paint.Net</span></span></strong> (Note, i have only dabbled with Paint.Net myself so i don't know how well it compares) <strong><span style="color:#80FF00">Link</span></strong>: <a href="http://www.getpaint.net/index.html" class="postlink">http://www.getpaint.net/index.html</a><br />
 
<ul>
<li><span style="font-size: 125%; line-height: normal"><strong><span style="color:#00AABB">Pros</span></strong></span><br />
<span style="color:#40AABB"></span>
<ul>
<li><strong>FREE!</strong></li>
<li>Lightweight.</li>
<li>Has support for many common file formats.[/color]</li>
</ul>
 <br />
<span style="font-size: 125%; line-height: normal"><strong><span style="color:#FF0000">Cons</span></strong></span><br />
<span style="color:#FF8040"></span>
<ul>
<li>Closed source while free... This means, any advancements in the application is at the whim of it's developers only and only when they have time to work on it.</li>
<li>Doesn't have all the features of professional suites.</li>
<li>"Random" user interface, while decent it's not comparable to other professional suites. And some functions just aren't where you want them to be or anywhere at all.</li>
<li>Overall, weak as an image editor IMHO. It barely makes the list.</li>
</ul>
[/color]</li>
</ul></li>
</ol>
<span style="color:#80BFFF">Note that there are countless other image editing applications out there as well as image format conversion tools.<br />
And then there's ETS 2 Studio, which technically removes the need for DDS saving/conversion. We shall take a closer look at ETS 2 Studio later on though as far as textures go. Don't get your hopes up, ETS 2 Studio is NOT an image editing program. (yet)<br />
<br />
This guide doesn't concern itself with any game version specifics, hence it can be applied to all versions of ETS 2, ATS and any other games beyond that uses DDS files. And even then, there are some details in the guide that should apply to any image formats for any foreseeable future.</span><br />
<span style="color:#808080"><span style="font-size: 85%; line-height: normal">------------------------------ END HEADER ------------------------------</span></span><br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">What is a texture?</span></span></strong><br />
<br />
What is a texture? Is it something you can run your finger along to feel bumps and ridges? Or is it about surface material properties, such as road texture that affect grip?<br />
Of course not!<br />
<br />
We are talking about textures for video games, images that are displayed on your screen with various transformations such as scaling, rotation and positioning.<br />
For example, here's a wall.<br />
<br />
<img src="http://images.lmfao.se/image/?img=wall1.png" class="postimage" alt="Image" /><br />
<br />
That looks very dull doesn't it? Imagine if we could liven it up a little?<br />
Well, here's the internets most favorite cat!<br />
<br />
<img src="http://images.lmfao.se/image/?img=cat.png" class="postimage" alt="Image" /><br />
<br />
Let's put this image onto the wall. Easy, just slap it on top and we are done, right?<br />
<br />
<img src="http://images.lmfao.se/image/?img=wall2.png" class="postimage" alt="Image" /><br />
<br />
There! Purrfection!<br />
... Well, it doesn't look right does it? It's as if somehow it's lacking perspective.<br />
So, with the magic of sloppy image editing, let's fix that!<br />
<br />
<img src="http://images.lmfao.se/image/?img=wall3.png" class="postimage" alt="Image" /><br />
<br />
Now were talking! Or nyanyanyanyanyanyanyanyanya or whatever...<br />
<br />
Ok, what is the point of this exercise though? Why did i bother showing you that?<br />
Textures (in a video game world) works much the same, you can "slap them on" or you can utilize maths to transform them in whatever way, shape or form you'd like.<br />
Here's where the distinction (if there ever was one, i might just have made it up) lies between your regular image (just the cat) and a texture. (the cat with perspective)<br />
Images are rectangular in shape whereas textures, which originally are rectangular, are meant to be deformed in some way. Textures will map to surfaces in game, be it stationary surfaces in two dimensions or ever rotating, moving and morphing surfaces in three dimensions.<br />
<br />
But before we go into those transformations (hence forth a collective term for rotation, scaling, positioning and warping) let's delve deeper into what makes up a texture / image.<br />
<br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">Behind the scenes (pixels) of an image</span></span></strong><br />
<br />
<span style="color:#FF8000"><strong>Do note, this will get technical but for the sake of this guide i want to do this bit to remove any doubt about what i will be saying later on.</strong></span><br />
<br />
It shouldn't come as a big surprise to you that in a digital world, all images shown to you are not some sort of photo album with physical paper and ink being shifted around. There is no army of tiny people running around inside your computer case and up/down your cables to present you with images of cats or whatnot.<br />
In digital imagery, images are nothing more than data describing what each and every pixel should look like.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">What is a pixel?</span></strong></span><br />
<br />
Well, to simplify things, your screen/tv/monitor has pixels. Quite a lot of them actually!<br />
If you put a magnifying glass to your monitor right now, this is what you would likely see:<br />
<br />
<img src="http://images.lmfao.se/image/?img=pixelzoom.png" class="postimage" alt="Image" /><br />
<br />
Each pixel has a <strong><span style="color:#FF0000">Red</span>, <span style="color:#00FF00">Green</span> and <span style="color:#0000FF">Blue</span></strong> shaded liquid crystal (Or the respectively colored Light Emitting Diodes if you have a LED monitor) which lets through more or less light from the fluorescent light(s) that shine inside your monitor with the brightest white color possible.<br />
Red, Green and Blue will henceforth be referred to as "RGB" for the sake of simplicity.<br />
<br />
Just as you may have played with colors as a kid, mixing two colors together to make a third color happen. Your monitor mixes these three colors (RGB) together which fools your eyes, assuming you are sitting at a certain distance away from your screen, into seeing one single color of the pixel.<br />
So in other words, if you put the Red crystal to maximum power and leave the Green and Blue crystals off, the white light that shines behind those crystals will only show the red color spectrum as the Green and Blue crystals blocks all light from coming through them.<br />
Hence, if you activate all three colors, Red, Green and Blue, you will see white because you are now presented with the full spectrum of colors.<br />
If you didn't know, the color white has all the visible colors in it. As shown if you shine white light through a prism. Or look at white light through prism glasses...<br />
<br />
<img src="https://lightingandceilingfans.com/wp-content/uploads/imgp/prism-lamp-9-4812.jpg" class="postimage" alt="Image" /><br />
<br />
To make a possibly long and technical story short, a pixel has varying strengths of Red, Green and Blue in it.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">How does the monitor know what strength to use for RGB</span></strong></span><br />
<br />
The process is pretty straight forward, through the cable going from your computer to your monitor there's a lot of data being transmitted every second.<br />
To give you an idea, if you have a 60 hz (Hertz) full HD monitor (1920x1080 pixels) there's 1920 times 1080 times 24 times 60 (1920*1080*24*60) bits, or electronic impulses if you will, of information going to your monitor EVERY second!<br />
That's right, there's roughly 3 BILLION electrical signals being sent through that small cable every second!!!<br />
<br />
Or to give you another example you might be able to relate to... Imagine if your internet was as fast as that...<br />
You would have a 3 GBit/s connection. If you are currently on a 30 MBit connection your monitor's cable is one hundred times faster.<br />
You could download (not that i condone such a thing) a DVD movie which is 4.7 Gigabytes in size in 12.5 seconds at those speeds.<br />
<br />
So, in simple terms, your computer sends information about each and every pixels components in groups of 24 bits per pixel.<br />
Each crystal, R, G and B respectively, makes use of 8 of those bits. This gives each crystal 256 possible settings where 0 means OFF and 255 means FULLY ON.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">But how does the computer know what to send to the monitor?</span></strong></span><br />
<br />
Let's put certain specifics aside and just look at the stream of data that your computer(s) Graphics Processing Unit, or GPU, uses.<br />
In the most simple terms, your computer stores ALL the data to be shown on screen in one long line of data. It starts with the pixel on the top left of your screen, going left to right and ending up at the bottom right corner of your screen.<br />
If you had a 4x4 pixel screen and you supplied these numbers...<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>255 255 255 255 0 0 0 255 0 0 0 255 0 0 0 255 255 255 255 0 0 0 255 0 0 0 255 0 0 0 255 255 255 255 0 0 0 255 0 0 0 255 0 0 0 255 255 255 255 0 0 0 255 0 0 0 255 0 0 0</code></pre>
</div>
Looking CLOSE at the crystals...<br />
<img src="http://images.lmfao.se/image/?img=pixeldata1.png" class="postimage" alt="Image" /><br />
<br />
Looking at the pixels from a distance...<br />
<img src="http://images.lmfao.se/image/?img=pixeldata2.png" class="postimage" alt="Image" /><br />
<br />
Subsequently, this is how images are stored on your computer's storage medium as well, albeit not as numbers but as bytes. Just a long stream of data.<br />
Though not all image formats are this straightforward, some formats will compress the pixel data to save space. Otherwise, to store an image that covers your whole screen (full HD monitor that is) it would be roughly 6 Megabytes in size per picture. Seeing as how you are likely to store thousands of images on your computer, those sizes would easily add up. Say you have a photo library with 10,000 photos in it. That would take up 60 Gigabytes of space!<br />
And don't even think about uncompressed full length movies! Movies are several images displayed in sequence after all...<br />
But i digress, typical JPEG (format) images can cut those 6 megabytes down to a mere 200 kilobytes per image with little perceptible loss, at least as far as photos go! For other images... Well, i will get to that!<br />
<br />
So now that you understand how images (textures) are stored digitally, we can move on to texture transformations!<br />
<br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">What is image/texture transformations?</span></span></strong><br />
<br />
I really COULD go into a lot of in depth math and technicalities that would normally take a very math inclined person (which i am not) to even begin to comprehend.<br />
But instead, here's a few links if you want to dig into the subject at more depth...<br />
<br />
<strong><span style="color:#FF8000">Don't read these unless you REALLY want to know more.</span></strong><br />
<br />
<a href="https://en.wikipedia.org/wiki/Texture_mapping" class="postlink">https://en.wikipedia.org/wiki/Texture_mapping</a><br />
<a href="https://en.wikipedia.org/wiki/Transformation_matrix" class="postlink">https://en.wikipedia.org/wiki/Transformation_matrix</a><br />
<a href="https://en.wikipedia.org/wiki/3D_projection" class="postlink">https://en.wikipedia.org/wiki/3D_projection</a><br />
<br />
But for the sake of simplicity, let's just look at what actually happens to the pixel data after it has been transformed. I will try to keep this as simple as possible so everyone can follow along.<br />
Let's begin with a simple copy operation. Or if you will, positioning.<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Pixel coordinates</span></strong></span><br />
<br />
To position something on a grid, you need a set of coordinates to work with.<br />
For example, on a chessboard you have grids named A-H, 1-8. Like this:<br />
<br />
<img src="http://images.lmfao.se/image/?img=chessboard.png" class="postimage" alt="Image" /><br />
<br />
This means that if you want a knight to move from C1 to A3 you can say just that. "Knight from C1 to A3" <span style="font-size: 85%; line-height: normal">(Ignoring any nomenclature that is normally used in chess.)</span><br />
The same goes for images, you have a coordinate system like this:<br />
<br />
<img src="http://images.lmfao.se/image/?img=coordinates.png" class="postimage" alt="Image" /><br />
<br />
I can give any number XY to refer to a specific pixel on grid. If i say "put a red pixel on 12, 4" then this is where the pixel would end up on the image:<br />
<br />
<img src="http://images.lmfao.se/image/?img=x12y4.png" class="postimage" alt="Image" /><br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Pixel regions, turn a stream of bytes into X &amp; Y coordinates</span></strong></span><br />
<br />
Now, what if i have this image...<br />
<br />
<img src="http://images.lmfao.se/image/?img=face.png" class="postimage" alt="Image" /><br />
<br />
And i want to place it on the grid at the same coordinates as the red pixel?<br />
First, we must know the dimensions of the image we want to place. In this case it's 19 x 19 pixels. This because we are not positioning a single pixel anymore, we are positioning a lot of pixels!<br />
<br />
<img src="http://images.lmfao.se/image/?img=facepos.png" class="postimage" alt="Image" /><br />
<br />
But why really do we need to know the dimensions of the image we are positioning?<br />
Without getting too much into technical details, remember how the pixel data is just a stream of bytes?<br />
That is, the pixels looks like this in data:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>XXXXXXXXXXXXXXXX</code></pre>
</div>
But we want the pixels presented like this:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>XXXX
XXXX
XXXX
XXXX</code></pre>
</div>
In other words, when we put the face image above on our grid we start with the first 19 pixels at coordinate [12, 4] and travel right along the X axis, one pixel at a time, until we've reached coordinate [31, 4].<br />
Then we go down to the next row (Y axis), thus starting at coordinate [12, 5] and doing the next 19 pixels from the face image's data stream. We keep on doing this until we have placed all of the 19*19 = 361 pixels.<br />
<br />
So, if you have a stream of pixel data for an image that is 50 x 50 pixels and you want to extract the data for the pixel at coordinate [37, 26] you would have to get the 50*26+37 = 1337'th entry in the data stream.<br />
<br />
With this newfound knowledge out of the way, we can look at another type of transformation, namely scaling.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Size does matter! Scaling textures.</span></strong></span><br />
<br />
Let's start with the most simple scale transform. Halving the size of an image.<br />
Well, you simply skip every other pixel to halve an images size!<br />
<br />
Here's a new image (20x20 pixels) that we will scale:<br />
<br />
<img src="http://images.lmfao.se/image/?img=pattern.png" class="postimage" alt="Image" /><br />
<br />
And here we placed the original (unscaled) image at [0,0] and the same image, at half it's size (10x10 pixels) at [0, 20].<br />
<br />
<img src="http://images.lmfao.se/image/?img=scale.png" class="postimage" alt="Image" /><br />
<br />
The red arrows show how the pixels shifted over in the scaling operation. As you can tell, a lot of the original image's details have gone missing because we are skipping pixels here.<br />
This is down to the type of scaling operation one is using though. In this one we are simply skipping pixels. You get dominant pixels that determine the end result.<br />
If however we scaled using a bilinear method, the whole resulting image would be a dull gray.<br />
<br />
Most video games uses bilinear or trilinear filtering, where filtering is another word for "what pixel data to keep, merge or discard" in this context. The end effect is that even scaled textures look OK to look at, you get a mix between various pixel colors all merged into one pixel or over the span of several pixels.<br />
This is an expensive operation but graphics processing units excel at these kinds of operations, hence all this magic takes place on the GPU in games and other graphics intensive applications. Even Windows uses the GPU for it's UI these days, hence why everything looks so fancy... If your OS had to use the CPU to do these calculations it would run very slow.<br />
<br />
But let's move on... What happens to the above test pattern if we scale up in a bi/trilinear environment?<br />
Well, this happens...<br />
<br />
<img src="http://images.lmfao.se/image/?img=scaleup.png" class="postimage" alt="Image" /><br />
<br />
Everything gets blurred!<br />
<br />
<strong><span style="color:#FF8000">Since other transformations are simply alterations of positioning and scaling, we won't go into any more details on this subject right now.</span></strong><br />
<br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">Different file formats, lossy compression and lossless compression</span></span></strong><br />
<br />
As I mentioned above, certain file formats (JPEG for instance) can compress images to reduce their footprints on your storage mediums.<br />
Some formats even have varying degrees of compression quality where you can set just how good the resulting image will look, at the expense of a larger file.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">No compression</span></strong></span><br />
<br />
As i explained above, image data is ultimately a representation of each pixel's color values. Not compressing this data means it takes up however much space is necessary to describe each pixel.<br />
One notable such file format is BMP (Bitmap) which, apart from a small header explaining the size of the image, stores every pixel AS IS. For all intents and purposes, if you took the pixel data stream and copied it to your GPU's screen buffer (google that) it would just show up on your monitor as such. This assuming the image is the same size as your screens current resolution of course. Otherwise you would get some very strange looking streaks of pixels on your screen.<br />
<br />
Clearly, no compression is a bad idea then, right?<br />
Not necessarily. If you have to pick between no compression and lossy compression then you want no compression for maximum quality.<br />
Back in the olden days before other lossless formats gained enough global spread, pure BMP files were the only format that everyone could work with that also didn't incur losses in quality.<br />
That is to say, even professional graphics artists used plain BMP files to share their work amongst each other.<br />
<br />
Some were smart though, they used ZIP and RAR archives to achieve lossless compression. In other words, they saved their image as BMP and then added the file to a ZIP, RAR, ARJ or other common compressed format before sending the file.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Lossy compression</span></strong></span><br />
<br />
What is "lossy" to begin with? Well, for an easy comparison imagine i suddenly suffered from the "lazy typing" syndrome...<br />
<br />
Take this text:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>I have been writing this guide for quite a while now, it&#39;s actually starting to affect my mental state.</code></pre>
</div>
Now, apply lossy compression on it using quality level 0, then decompress it again:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>I haf ben writin tis guid for qute whil no, is actully strtin to afec my mntal stat.</code></pre>
</div>
Of course, with lossy compression at quality level max (100) the end result might be:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>I have been writin this guide for quite a while no, it&#39;s actualy starting to afect my mental stat.</code></pre>
</div>
Still some losses but can actually be read.<br />
<br />
The most commonly used lossy compression format is that of JPEG (Joint Photographic Experts Group) image files and it's movie equivalent, MPEG. (Moving Picture Experts Group)<br />
I will not explain the format in depth here as it goes beyond the intents of this guide, but here's a number of examples of what JPEG compression does to an image at various quality levels. Note that this loss is irrecoverable.<br />
<br />
Original uncompressed image:<br />
<img src="http://images.lmfao.se/image/?img=uncompressed.png" class="postimage" alt="Image" /><br />
<br />
JPEG compressed image, quality 60:<br />
<img src="http://images.lmfao.se/image/?img=compressed60.jpg" class="postimage" alt="Image" /><br />
<br />
JPEG compressed image, quality 0:<br />
<img src="http://images.lmfao.se/image/?img=compressed00.jpg" class="postimage" alt="Image" /><br />
<br />
Not that big of a deal really. Well, unless you would like a closeup!<br />
<br />
Original:<br />
<img src="http://images.lmfao.se/image/?img=uncompressedclose.png" class="postimage" alt="Image" /><br />
<br />
Compressed:<br />
<img src="http://images.lmfao.se/image/?img=compressedclose.png" class="postimage" alt="Image" /><br />
<br />
And even if you use the best compression quality, there's still going to be ever so slight changes in the original image. These changes makes the image harder to work with inside image editing programs.<br />
Hence, my advice (and plea) to you is to never save source materials in JPEG or other lossy compression formats. The artifacts created by these formats means one can no longer select large swaths of the same color as the algorithm equalizes these colors and/or blockifies it as evident in the last image.<br />
<br />
But then again, if file size is all that matters to you. The original image at the top is 592 Kb in size, the one with compression quality at 60 is 101 Kb in size. That is, the compressed image is one sixth the size of the losslessly compressed one.<br />
All i know is, i prefer lossless any day of the week. Which brings us to... <span style="font-size: 85%; line-height: normal">(And don't worry, i will get to DDS files later)</span><br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Lossless compression</span></strong></span><br />
<br />
The main difference here is that when you decompress the data it's exactly the same as it was before you compressed it. To the last letter.<br />
PNG, TIFF and some other file formats employ lossless compression. It's exactly the same as saving an image as BMP and then putting it into a ZIP or RAR archive.<br />
These file formats have those compression methods built into them.<br />
<br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">Putting it all together, DDS files and games</span></span></strong><br />
<br />
DDS stands for Direct Draw Surface and is a relic of old times past. Long back when DirectX came not only with Direct 3D but the suitably named (not) 2D drawing library called Direct Draw. These days they have corrected that and are now calling it Direct 2D like it should have been called from the beginning.<br />
<br />
DDS files is yet another image format amongst many many others. What sets this image format apart is that it has gained MASSIVE support around the world. Even graphics libraries that want nothing to do with Microsofts DirectX monopoly eventually comes face to face with the fact, DDS is here to stay in video gaming country.<br />
That and the fact that all GPU's today have special support for DDS data. They can accept DDS surfaces "raw", decompress (if they are) them and draw them on a mesh in real time with almost no overhead. This (assuming you are using compressed DDS textures) not only saves on the amount of memory you need to allocate, it also greatly simplifies the process of getting image data to the GPU. But best of all, since you can send compressed DDS streams to the GPU you don't use up as much bandwidth on your PCI-E bus.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Use DDS compression or not?</span></strong></span><br />
<br />
However, all is fine and dandy until you actually see what a compressed DDS file looks like. Especially when you scale it up, as you would if you ever happened to get too close to the textured surface where a compressed DDS file is used.<br />
Ok, enough small talk. Let's take a look at a typical, compressed, DDS file.<br />
<br />
Note, all three images here were made in 256x256 pixels. I have scaled them up by a factor of three to show the differences more clearly.<br />
Imagine you were looking at an object that is 1x1 meters in size at a distance of 3 meters. Then you moved closer until you were just one meter away from the object. The texture doesn't change, it's just enlarged / scaled up, this is what you would see with...<br />
<br />
Original image:<br />
<img src="http://images.lmfao.se/image/?img=originalDDS.png" class="postimage" alt="Image" /><br />
<br />
Using DDS compression:<br />
<img src="http://images.lmfao.se/image/?img=compresseddds.png" class="postimage" alt="Image" /><br />
<br />
Using DDS compression that doesn't come from (professional grade) NVidia DDS tools:<br />
<img src="http://images.lmfao.se/image/?img=compresseddds2.png" class="postimage" alt="Image" /><br />
<br />
Clearly, even DDS files suffer (sometimes greatly) from blockiness and color space issues. These artifacts would show up in game clear as day, especially during daytime!<br />
Furthermore, it really depends on what colors you are using in your image due to how the DDS format works. Some colors will be blocky, even the professional algorithm can't deal with certain color variances.<br />
Hence, if you are making truck skins for example then some will turn out fine with compression but then one day you will try and combine two colors that clearly doesn't work out in the DDS format no matter which DDS writing software you use.<br />
<br />
So again, i must stress the power of not using compressed formats and instead compress the file itself with an archiver. Which is very much possible since any ETS 2 / ATS mod archive is just a ZIP archive and you can select what files to compress and how much to compress them by.<br />
<br />
Uncompressed DDS files are not that different from BMP files by the way. Header followed by a large stream of data to be put right to the GPU's screen buffer, little to no processing needed.<br />
<br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">OK, FINE... What options should i pick when i save DDS textures?</span></span></strong><br />
<br />
It depends on what you are working on. Here's a few options which in some way or another are common to any image editing or DDS conversion application.<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">DXT 1, DXT 3, DXT 5, BC1, BC2, BC3 etc</span></strong></span><br />
<br />
These are all compressed formats. It rarely matters which one you choose unless you are working with transparency.<br />
If you are working with transparency or DDS files with an alpha channel you want to pick DXT 5.<br />
If your texture doesn't have transparency or an alpha channel you can use DXT 1 and save a few bytes.<br />
<br />
In any other case, if given the option to pick compression, select "none".<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">8.8.8, 8.8.8.8, RGB8, RGBA8</span></strong></span><br />
<br />
Remember what i said about how the pixel's color components (RGB) have 8 bits of data each? Well, this is related to that!<br />
These are the bit-depths used. Depending on the application, you get to select this in one drop down list or one separate from selecting the compression level.<br />
<br />
8.8.8 or RGB8 and 8.8.8.8 or RGBA8 respectively are uncompressed formats. But pay attention, there are more than one type of format with similar names. You want to use the RGB formats here!<br />
The first two are without an alpha channel / transparency and the latter two are with an alpha channel / transparency.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">BGR / ABGR options...</span></strong></span><br />
<br />
Don't...<br />
Unless you want Red to be Blue and Blue to be Red or...<br />
Alpha channel / transparency to be Red, Blue to be Green and Green to be Alpha channel / transparency.<br />
<br />
These formats are used in other games but not games from SCS Software.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">16 Bits per channel formats. 16.16 etc.</span></strong></span><br />
<br />
Unless you work on Normal Maps (which also implies you don't need this guide really) you needn't bother with these special formats.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">16 Bit formats, 5.6.5 or R5G6B5 etc.</span></strong></span><br />
<br />
While they would technically work fine in game. You really don't want 65 thousand colors when you can have 16.7 Million of them.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Mipmaps</span></strong></span><br />
<br />
Will your texture be seen from a distance in game? That is, can you move away from or towards your texture or will it be viewed in a mirror?<br />
If yes, then do generate mipmaps.<br />
Do NOT use existing mipmaps... This is for advanced users only and goes beyond the scope of this guide.<br />
<br />
But what are mipmaps really? Well, the short and simple is, mipmaps are used whenever the texture becomes smaller than half it's previous size.<br />
Here's what a mipmapped image actually looks like, using the option to load mipmaps when opening a DDS file:<br />
<br />
<img src="http://images.lmfao.se/image/?img=mipmaps.png" class="postimage" alt="Image" /><br />
<br />
As you can see, it's the same image scaled down to half the size of the one left of it over and over again.<br />
Imagine that image was displayed on a cube. As you move further away from the cube in a 3D world, the smaller the texture becomes. Thus, you can save a lot of GPU performance by using the smaller mipmaps when the object is at a far enough distance.<br />
The last mipmap is just one single pixel. If your cube is that far away, all the GPU really does is draw that one pixel and then it's finished. Rather than going over the entirety of the image needlessly.<br />
<br />
There's a few neat tricks one can do with mipmaps but again, it goes beyond the scope of this guide. Quite simply though, if you want a texture to look different when far away, this is how you would change it.<br />
One notable example is light flare mods, which changes how light flares look when further away from the viewer.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">All other options...</span></strong></span><br />
<br />
Goes WAAAY beyond the scope of this guide. Seriously, don't touch!<br />
Restore to defaults if you managed to change anything you shouldn't have changed.
</div>
<div id="sig534846" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p534847" class="post has-profile bg1">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content534847">
<h3 id="guide-working-with-textures-images-for-games.-2"><a href="#p534847">[GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=534847&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=534847&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534847">#2</a></span> <a href="./viewtopic.php?p=534847&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534847" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>07 Mar 2016 03:01</p>
<div class="content">
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">Putting pixels in a blender, Alpha channels and color blending techniques.</span></span></strong><br />
<br />
In certain cases we might want to combine pixels to form a 3rd representation of a pixel. For example, what if we want to show someone via an image what happens when you combine red colors with green colors?<br />
If you were to solve this problem manually you would have to explicitly set each pixels Red and Green color channels to the appropriate values to show how they interact with each other.<br />
For example, let the following image be defined as:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>Red channel will be full 255 for the first half of the image and then linearly decreasing from 255 to 0 for the next half of the image.
Green channel will increase linearly from 0 to 255 for the first half of the image and then full 255 for the last half of the image.</code></pre>
</div>
<img src="http://images.lmfao.se/image/?img=grad1.png" class="postimage" alt="Image" /><br />
<br />
While this is fine and dandy for a simple gradient like this, what if we have two images that we want to add together to make a third?<br />
Say we have a red gradient and a green gradient and we want to draw them on top of each other with their colors blended?<br />
That is to say, take these two images...<br />
<br />
<img src="http://images.lmfao.se/image/?img=redgrad.png" class="postimage" alt="Image" /><br />
<img src="http://images.lmfao.se/image/?img=greengrad.png" class="postimage" alt="Image" /><br />
<br />
And put them on top of each other to make this...<br />
<br />
<img src="http://images.lmfao.se/image/?img=grad1.png" class="postimage" alt="Image" /><br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Blending operations</span></strong></span><br />
<br />
If you remember our exercise from before (previous post) with the smiley face that we "pasted on" at a specific position, we simply took the pixel data of that smiley face and forcefully copied it to the canvas.<br />
That kind of operation (<a href="https://msdn.microsoft.com/en-us/library/windows/desktop/dd183370%28v=vs.85%29.aspx?f=255&amp;MSPPError=-2147217396" class="postlink">SRCCOPY</a>) simply overwrites the existing pixel data with new pixel data, discarding any existing pixel data.<br />
If we first drew our red gradient and then drew our green gradient to the canvas using that operation, the resulting image would be the same as the green gradient... Not what we want!<br />
<br />
For this we need to use image blending operations. Also known as <a href="https://en.wikipedia.org/wiki/Blend_modes" class="postlink">Blend Modes</a>!<br />
In this case, we are looking for a simple addition (ADD / SRCPAINT) blend operation. Which can be defined as:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>[R₁+R₂,G₁+G₂,B₁+B₂]

or...

Red   = Red₁ + Red₂
Green = Green₁ + Green₂
Blue  = Blue₁ + Blue₂

Where either channel is clamped to a minimum value of 0 and a maximum value of 255. Neither -1 nor 256 is possible!</code></pre>
</div>
Applying this blending operation as we combine the pixels of the canvas with those of the gradients we would get to the desired result with a red-&gt;yellow-&gt;green gradient.<br />
The benefit to this blending operation is we now no longer have to manually describe what each pixel should look like when we combine two images together.<br />
For example, take these two cats:<br />
<br />
<img src="http://images.lmfao.se/image/?img=cat2.png" class="postimage" alt="Image" /><br />
<img src="http://images.lmfao.se/image/?img=cat3.png" class="postimage" alt="Image" /><br />
<br />
Putting them onto the canvas using the ADD blending operation from above would give you this:<br />
<br />
<img src="http://images.lmfao.se/image/?img=cataddblend.png" class="postimage" alt="Image" /><br />
<br />
It might not look pretty but that's beside the point, with blending operations you can combine color channels in many different ways.<br />
This was just one example of many!<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Multiplication and normalization</span></strong></span><br />
<br />
Consider the following blending operation...<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>[R₁*R₂,G₁*G₂,B₁*B₂]</code></pre>
</div>
It looks quite similar to the ADD operation from before but instead of addition we are now doing multiplication. Hence it's a MULTIPLY, or MULT for short, operation.<br />
Before we proceed, you might have realized that multiplying is going to present a problem. For example, 20*20 is 400, which goes waaay beyond the upper limit of 255!<br />
In reality (and opposed to what i have written in the code section above on the ADD operation) blending operations are performed on normalized colors.<br />
<br />
Before any blend operations are run, all color channels are normalized. That is...<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>Rn = R / 255
Gn = G / 255
Bn = B / 255</code></pre>
</div>
In effect, if your red channel is set to 255 the normalized value is 1.0 whereas if your red channel is set to 128 then the normalized value is 0.50196078431, which in of itself will present a problem due to floating point precision but let's ignore that for now and just realize that exactly "half red" isn't actually possible in RGB space.<br />
<br />
The result of normalizing the colors though is that instead of multiplying 20 by 20 we are now multiplying 0.07843137254 by 0.07843137254 which gives us 0.00615148019!<br />
After the blend operation is finished, the result is then multiplied by 255 again. This means that if the color channel is 20 on both pixels you want to blend the end result of the MULT operation is 1.56 and since RGB channels only accept WHOLE integers it would be rounded off to either 1 or 2 depending on the software.<br />
Normally though, one would use mid-point rounding. That is, 0.50001 is 1 whereas 0.49999 is 0.<br />
<br />
So, if we take this cat...<br />
<br />
<img src="http://images.lmfao.se/image/?img=cat2.png" class="postimage" alt="Image" /><br />
<br />
and apply this star...<br />
<br />
<img src="http://images.lmfao.se/image/?img=star.png" class="postimage" alt="Image" /><br />
(Ignore the fact that the background on the star is black, image hosting issues)<br />
<br />
Using the MULT operation, we get this...<br />
<br />
<img src="http://images.lmfao.se/image/?img=catmultblend.png" class="postimage" alt="Image" /><br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Alpha channels, alpha compositing</span></strong></span><br />
<br />
RGB channel blending operations only take you so far. Sometimes you just want an image to be semi transparent.<br />
That is, you want to add equal amounts of pixel data to the existing canvas for each R, G and B channel.<br />
<br />
For instance, could define a blending operation like so:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>[(R₁+R₂)*0.5,(G₁+G₂)*0.5,(B₁+B₂)*0.5]</code></pre>
</div>
Which would ADD the images together and then multiply them by 0.5.<br />
Not only is this blending operating inflexible, there's a fixed 0.5 in there... It's also not good enough for transparency. But it does raise the question, how can we make it inflexible?<br />
That is, how can we change the fixed 0.5 value over to something we can set ourselves in the pixels data without altering the RGB channels?<br />
<br />
Easy! We simply add another channel!<br />
So far, we have only worked on RGB channels. It's all we need to realize the end result on our monitor. But as demonstrated above, we sometimes need MORE data when we want to combine one pixel with another or one whole image with another.<br />
Many image formats provide support for a fourth channel, called the ALPHA channel. This means, each pixel has 32 bits of data rather than just 24 bits. The first or last byte (last 8 bits) is the alpha channel and it doesn't directly affect the values in the RGB channels. It is only used by blending operations to define how the pixels are combined with already existing pixels to which the image is drawn on top of.<br />
<br />
Hence, even though the blending operation isn't something we want to use for image transparency, we can now change it to:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>[(R₁+R₂)*A₁,(G₁+G₂)*A₁,(B₁+B₂)*A₁]</code></pre>
</div>
Thus making it so the blend operation isn't static anymore. Whatever the value of the first image's alpha channel effects how the RGB channels will look after the operation finishes.<br />
For more information on how alpha compositing actually works, i will have to refer you to this article: <a href="https://en.wikipedia.org/wiki/Alpha_compositing" class="postlink">https://en.wikipedia.org/wiki/Alpha_compositing</a><br />
<br />
This because the point of the guide isn't so much about teaching you everything there is about blending operations. It's about giving you a wide and basic understanding of how it relates to games and textures.<br />
It just helps me help you understand what is to come next!<br />
Also, while i originally intended to explain how to use your image editing software to work with alpha channels. I just don't see the point of it since all of this can be learned from the countless resources online for each image editing software.<br />
As long as you know what an alpha channel is and what it's purpose is, we can move on!<br />
<br />
<br />
<strong><span style="font-size: 200%; line-height: normal"><span style="color:#BFFF00">How games make use of alpha channels besides transparency</span></span></strong><br />
<br />
Aside from transparency, the alpha channel has many other uses. As i already explained above, the alpha channel is just a 4th parameter used in images to affect blending operations. Without it, blending operations would have to be hardcoded when you need the RGB channels for actually representing a color.<br />
So what other possible uses are there for the alpha channel, besides transparency?<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">And the engine said "let there be light" and there was light - Rendering engine for dummies, 1:3</span></strong></span><br />
<br />
What if you wanted to make pixels lighter? This is easy, just use the ADD operation!<br />
Take this cat...<br />
<br />
<img src="http://images.lmfao.se/image/?img=cat2.png" class="postimage" alt="Image" /><br />
<br />
And this image...<br />
<br />
<img src="http://images.lmfao.se/image/?img=brrgrr.png" class="postimage" alt="Image" /><br />
<br />
Put them together using the ADD blending operation and you get this...<br />
<br />
<img src="http://images.lmfao.se/image/?img=brrgrrcat.png" class="postimage" alt="Image" /><br />
<br />
Does anyone besides me see how wasteful this is? The text is gray... That is, each of the RGB channels have the same value (in this case, 79) so what if one re-wrote the ADD blending operation to this instead:<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>[R+A,G+A,B+A]</code></pre>
</div>
That is, add whatever value of A to R, G and B respectively and you would get exactly the same effect. Since the alpha channel can be stored with the one and same image we can save a lot of space!<br />
This is exactly how the game uses the alpha channel.<br />
<br />
One such example can be found with the backlit light box on the Volvo FH 2012...<br />
<br />
During day:<br />
<a href="http://images.lmfao.se/image/?img=11370271716_9d29de42d7_o.png" class="postlink"><img src="http://images.lmfao.se/image/?img=11370271716_9d29de42d7_o.png&amp;width=960" class="postimage" alt="Image" /></a><br />
<strong><span style="color:#808080">Click for full size</span></strong><br />
<br />
During night:<br />
<a href="http://images.lmfao.se/image/?img=11370237645_fe88b4a7c1_o.png" class="postlink"><img src="http://images.lmfao.se/image/?img=11370237645_fe88b4a7c1_o.png&amp;width=960" class="postimage" alt="Image" /></a><br />
<strong><span style="color:#808080">Click for full size</span></strong><br />
<br />
One who would otherwise think the light box lights up with an actual lamp behind it will now realize that there is no such lamp, it's just a blending operation!<br />
The same goes for the lights on the top of the cabin and the DRL (Daylight running lights) etc.<br />
<br />
Let's take a look at that Volvo FH 2012's lightbox DDS file...<br />
<br />
RGB channels:<br />
<img src="http://images.lmfao.se/image/?img=waberrgb.png" class="postimage" alt="Image" /><br />
<br />
Alpha channel:<br />
<img src="http://images.lmfao.se/image/?img=waberalpha.png" class="postimage" alt="Image" /><br />
<br />
One thing you might have noticed here though is, the blending operation also masks (makes transparent) anything in the alpha channel that has a value of 0.<br />
Hence, the yellow box at the bottom of the RGB channel above is not what the final result looks like on the truck. Only the part of the RGB channel that has a corresponding non-zero value in the alpha channel is displayed.<br />
But besides that little niggle, the alpha channel is also used to define which pixels light up during the night and which pixels doesn't.<br />
<br />
<br />
<span style="color:#80BFFF"><strong><span style="font-size: 110%; line-height: normal">Specular and reflectivity maps</span></strong></span><br />
<br />
Aside from simple ADD brightness blending modes. There's other uses for the alpha channel.<br />
Without going into too much detail on what specularity and reflection actually is, consider the following...<br />
<br />
Specularity is how shiny a surface is perceived. The higher the value of specularity is, the brighter that surface will look when light hits the surface.<br />
Reflectivity on the other hand is how "mirror like" the surface is. A high reflectivity value means you see other object being reflected off the surface. In the case of this game (ETS 2 or ATS), reflection is just another texture that is passed over the surface of the 3D model with some semi-transparency applied to it and a bunch of transformations that depend on the viewer's angle and the angle of the various surfaces which it is cast upon.<br />
Again, i don't want to go into too much detail on these two effects. Just see them as one part ADD blending operation (specularity) and one part SRC over DEST (transparency, alpha compositing) blending operation with a bunch of math behind them.<br />
<br />
What i DO want to get into however is how the alpha channel affects these two.<br />
Take an airbrush truck skin as an example, the colors of the truck are defined by the RGB channels. This is all fine and dandy, you now have a truck with nice artwork all over it.<br />
How as we both know, you can apply clear lacquer to the whole truck and give it a nice glossy and reflective surface. Or you can apply a matte lacquer to give it a matte surface that neither reflects nor shines.<br />
<br />
Or you can do both!<br />
That is, give it a nice golden and reflective color all round. Then paint a logo that you want to have stand out so you apply a matte coat to that logo. Or the other way around if you want a nice matte black truck with a shiny and reflective logo on it.<br />
<br />
In other words, the alpha channel in this case decides just how the pixel shader (google that) works that particular part of the surface. A low alpha value makes the truck shiny and reflective whereas a high alpha value makes it matte and non-reflective.<br />
<br />
Here's a few examples of how it looks in game when applied to a trailer, courtesy of <a href="http://forum.scssoft.com/memberlist.php?mode=viewprofile&amp;u=142452" class="postlink">Dogface</a>. Thank you <a href="http://forum.scssoft.com/memberlist.php?mode=viewprofile&amp;u=142452" class="postlink">Dogface</a>!<br />
<br />
<img src="http://images.lmfao.se/image/?img=Cadde_Black.png" class="postimage" alt="Image" /><br />
<br />
<img src="http://images.lmfao.se/image/?img=Cadde_White.png" class="postimage" alt="Image" /><br />
<br />
<img src="http://images.lmfao.se/image/?img=Cadde_Letters.png" class="postimage" alt="Image" /><br />
<br />
And that concludes my bit on alpha channels for this time.
</div>
<div id="sig534847" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p534848" class="post has-profile bg2">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content534848">
<h3 id="re-guide-working-with-textures-images-for-games."><a href="#p534848">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=534848&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=534848&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534848">#3</a></span> <a href="./viewtopic.php?p=534848&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534848" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>07 Mar 2016 03:01</p>
<div class="content">
<span style="font-size: 150%; line-height: normal"><strong>This is a copy pasta from another thread. It makes sense to keep it here as well.</strong></span><br />
<br />
------------------------------------------------<br />
<br />
So i will come up with a sample then... (You can download all the files here: <a href="https://www.dropbox.com/sh/xkg3ys1seqz2pn9/AADUf2EpRhUMABGT9DEzPq66a?dl=0" class="postlink">https://www.dropbox.com/sh/xkg3ys1seqz2 ... Pq66a?dl=0</a>)<br />
<br />
Here's my source image:<br />
<img src="https://puu.sh/wWeOA/b3b63eff97.png" class="postimage" alt="Image" /><br />
<br />
I've left it semi-sharp, with different colors and a gradient background to better illustrate where and how different DDS encoding algorithms can fail.<br />
And let's cut straight to the conclusion for once:<br />
<br />
<img src="https://puu.sh/wWexE/d731d6bf21.png" class="postimage" alt="Image" /><br />
<br />
What you are looking at in the image above is the source material, saved with DXT 5 compression in the various applications.<br />
Then i used a DIFFERENCE layer effect between the source and the DXT 5 data. And i emphasized that difference using this tool in Photoshop:<br />
<br />
<img src="https://puu.sh/wWeEQ/2452eca43c.png" class="postimage" alt="Image" /><br />
<br />
In other words, i brought all the differences to light, using the same template setting for each DDS saved from the various encoders.<br />
<br />
Now then, how would one interpret that?<br />
For starters, less luminosity (brightness) is GOOD.<br />
And less noise is GOOD. Unless the noise is "well ordered". Then it's called dithering and is also GOOD.<br />
Finally, any form of artifacts is BAD. Artifacts may be clumps of colors (blocks) or thin streaks.<br />
<br />
And that's where i will change my stance on which one between Paint.Net and Gimp is better. Gimp fails horribly in this in depth comparison. Besides, Gimp produces a very visual artifact even without making a DIFF!<br />
In other words, i would prefer Paint.Net over Gimp in this case. But that being said, each of the two application (Gimp vs Paint.Net) has their limitations with various colors. Something i've rarely seen with PS or DirectXTex.<br />
<br />
Looking at the comparisons you should also note that PS produces the overall least luminous DIFF. This means, PS stays as close to the original colors of the source as it possibly can.<br />
It also accomplishes this without much dithering. Which in turn results in a much cleaner looking texture when observed from anywhere closer than a 1:1 pixel ratio. (That is, if the texture is zoomed in in game, you will still be hard pressed to see any discrepancies)<br />
But, PS does suffer from some artifacts, such as streaking below the bottom right paw and streaking inside the rightmost toe.<br />
<br />
Looking at DirectXTex, the approach is completely different from PS. Here the focus lies on dithering. Very good dithering i might add. The luminosity tells us that preserving the original colors isn't as important as providing an artifact free image.<br />
The lack of any immediately perceivable artifacts tells me that DirectXTex is better than PS. But on the other hand, PS does have the benefit of not altering the original colors too much.<br />
If you don't understand what dithering is however, the difference might not make much sense to you. So read about dithering.<br />
<br />
Now we move on to Paint.Net, where their approach seems to be a medium between dithering and correct colors. The problem with this approach is that the dithering becomes half-bad and the colors suffer the same fate.<br />
And Paint.Net gets some visual artifacting (even without DIFF) because of it.<br />
<br />
And finally, we get to Gimp... Where i really can't make heads or tails of what they've been trying to accomplish. Perhaps they are trying to do what PS does, but fails because their formulas aren't that great.<br />
Either way, i see a lot of similarities between Gimp and PS (which may be why i've preferred Gimp before) but it all crumples because of this particular background gradient i've used.<br />
<br />
<strong><span style="font-size: 150%; line-height: normal">Now then, let's take a closer look at some of the hard edges and finer details.</span></strong><br />
<img src="https://puu.sh/wWgcg/ee31adbab9.gif" class="postimage" alt="Image" /><br />
<br />
Not that big of a difference up close like this. But what happens if we add some text to the original?<br />
Here's our new original:<br />
<br />
<img src="https://puu.sh/wWhbb/2c3e79be24.png" class="postimage" alt="Image" /><br />
<br />
And here's the one area that is the most affected amongst all three DDS encoders:<br />
<br />
<img src="https://puu.sh/wWhcX/957f4c88d0.gif" class="postimage" alt="Image" /><br />
<br />
So, as you can see... As soon as you add small details. Even if it's a thin line, text or even a sharp edge like a solid color rectangle. Each encoder immediately has issues with that because of how the DDS compression works. It works in 4 by 4 pixel blocks and it must solve any situation inside those blocks using a limited set of tools.<br />
On other words, it's an unsolvable equation! And that's why i always save DDS files without compression!<br />
And should the file size be too big for whatever reason, i'd rather downsample without compression. Just look at the original from above and compare that with the 1024x1024 downsample i've made and zoomed to the same size here:<br />
<br />
<img src="https://puu.sh/wWhpP/42202426c4.png" class="postimage" alt="Image" /><br />
<br />
Sure, it looks a bit blurry. But at least there's no artifacting. It's how it would look in game if the original was 2048x2048 and you then downsampled it to 1024x1024 pixels and saved without DXT 5 etc.<br />
<br />
-----------------------------------------------------------------------------<br />
Finally, here's a copy paste from my CMD window when using DirectXTex.<br />

<div class="codebox">
<p>Code: <a href="#">Select all</a></p>
<pre><code>G:\Downloads&gt;texconv.exe
Microsoft (R) DirectX Texture Converter (DirectXTex version)
Copyright (C) Microsoft Corp. All rights reserved.

Usage: texconv &lt;options&gt; &lt;files&gt;

   -r                  wildcard filename search is recursive
   -w &lt;n&gt;              width
   -h &lt;n&gt;              height
   -m &lt;n&gt;              miplevels
   -f &lt;format&gt;         format
   -if &lt;filter&gt;        image filtering
   -srgb{i|o}          sRGB {input, output}
   -px &lt;string&gt;        name prefix
   -sx &lt;string&gt;        name suffix
   -o &lt;directory&gt;      output directory
   -y                  overwrite existing output file (if any)
   -ft &lt;filetype&gt;      output file type
   -hflip              horizonal flip of source image
   -vflip              vertical flip of source image
   -sepalpha           resize/generate mips alpha channel separately
                       from color channels
   -wrap, -mirror      texture addressing mode (wrap, mirror, or clamp)
   -pmalpha            convert final texture to use premultiplied alpha
   -alpha              convert premultiplied alpha to straight alpha
   -pow2               resize to fit a power-of-2, respecting aspect ratio
   -nmap &lt;options&gt;     converts height-map to normal-map
                       options must be one or more of
                          r, g, b, a, l, m, u, v, i, o
   -nmapamp &lt;weight&gt;   normal map amplitude (defaults to 1.0)
   -fl &lt;feature-level&gt; Set maximum feature level target (defaults to 11.0)

                       (DDS input only)
   -t{u|f}             TYPELESS format is treated as UNORM or FLOAT
   -dword              Use DWORD instead of BYTE alignment
   -badtails           Fix for older DXTn with bad mipchain tails
   -xlum               expand legacy L8, L16, and A8P8 formats

                       (DDS output only)
   -dx10               Force use of &#39;DX10&#39; extended header

   -nologo             suppress copyright message
   -timing             Display elapsed processing time

   -singleproc         Do not use multi-threaded compression
   -gpu &lt;adapter&gt;      Select GPU for DirectCompute-based codecs (0 is default)
   -nogpu              Do not use DirectCompute-based codecs
   -bcuniform          Use uniform rather than perceptual weighting for BC1-3
   -bcdither           Use dithering for BC1-3
   -bcmax              Use exhaustive compression (BC7 only)
   -bcquick            Use quick compression (BC7 only)
   -wicq &lt;quality&gt;     When writing images with WIC use quality (0.0 to 1.0)
   -wiclossless        When writing images with WIC use lossless mode
   -wicmulti           When writing images with WIC encode multiframe images
   -aw &lt;weight&gt;        BC7 GPU compressor weighting for alpha error metric
                       (defaults to 1.0)
   -c &lt;hex-RGB&gt;        colorkey (a.k.a. chromakey) transparency
   -tonemap            Apply a tonemap operator based on maximum luminance
   -x2bias             Enable *2 - 1 conversion cases for unorm/pos-only-float

   &lt;format&gt;: R32G32B32A32_FLOAT R32G32B32A32_UINT R32G32B32A32_SINT
      R32G32B32_FLOAT R32G32B32_UINT R32G32B32_SINT R16G16B16A16_FLOAT
      R16G16B16A16_UNORM R16G16B16A16_UINT R16G16B16A16_SNORM
      R16G16B16A16_SINT R32G32_FLOAT R32G32_UINT R32G32_SINT
      R10G10B10A2_UNORM R10G10B10A2_UINT R11G11B10_FLOAT R8G8B8A8_UNORM
      R8G8B8A8_UNORM_SRGB R8G8B8A8_UINT R8G8B8A8_SNORM R8G8B8A8_SINT
      R16G16_FLOAT R16G16_UNORM R16G16_UINT R16G16_SNORM R16G16_SINT
      R32_FLOAT R32_UINT R32_SINT R8G8_UNORM R8G8_UINT R8G8_SNORM
      R8G8_SINT R16_FLOAT R16_UNORM R16_UINT R16_SNORM R16_SINT
      R8_UNORM R8_UINT R8_SNORM R8_SINT A8_UNORM R9G9B9E5_SHAREDEXP
      R8G8_B8G8_UNORM G8R8_G8B8_UNORM BC1_UNORM BC1_UNORM_SRGB BC2_UNORM
      BC2_UNORM_SRGB BC3_UNORM BC3_UNORM_SRGB BC4_UNORM BC4_SNORM
      BC5_UNORM BC5_SNORM B5G6R5_UNORM B5G5R5A1_UNORM B8G8R8A8_UNORM
      B8G8R8X8_UNORM R10G10B10_XR_BIAS_A2_UNORM B8G8R8A8_UNORM_SRGB
      B8G8R8X8_UNORM_SRGB BC6H_UF16 BC6H_SF16 BC7_UNORM BC7_UNORM_SRGB
      AYUV Y410 Y416 YUY2 Y210 Y216 B4G4R4A4_UNORM

   &lt;filter&gt;: POINT LINEAR CUBIC FANT BOX TRIANGLE POINT_DITHER
      LINEAR_DITHER CUBIC_DITHER FANT_DITHER BOX_DITHER TRIANGLE_DITHER
      POINT_DITHER_DIFFUSION LINEAR_DITHER_DIFFUSION CUBIC_DITHER_DIFFUSION
      FANT_DITHER_DIFFUSION BOX_DITHER_DIFFUSION TRIANGLE_DITHER_DIFFUSION

   &lt;filetype&gt;: BMP JPG JPEG PNG DDS TGA HDR TIF TIFF WDP HDP JXR

   &lt;feature-level&gt;: 9.1 9.2 9.3 10.0 10.1 11.0 11.1 12.0 12.1

   &lt;adapter&gt;:
      0: VID:10DE, PID:13C0 - NVIDIA GeForce GTX 980

G:\Downloads&gt;texconv.exe -f BC3_UNORM -m 12 -ft DDS paw.png
Microsoft (R) DirectX Texture Converter (DirectXTex version)
Copyright (C) Microsoft Corp. All rights reserved.

reading paw.png (2048x2048 R8G8B8A8_UNORM 2D) as (2048x2048,12 BC3_UNORM 2D α:Opaque)
writing paw.DDS

G:\Downloads&gt;</code></pre>
</div>
</div>
<div id="sig534848" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p534849" class="post has-profile bg1">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content534849">
<h3 id="re-guide-working-with-textures-images-for-games.-1"><a href="#p534849">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=534849&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=534849&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534849">#4</a></span> <a href="./viewtopic.php?p=534849&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p534849" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>07 Mar 2016 03:01</p>
<div class="content">
<span style="font-size: 200%; line-height: normal">Post something!</span><br />
<br />
As long as it's related to the threads topic that is...!
</div>
<div id="sig534849" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p539877" class="post has-profile bg2">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content539877">
<h3 id="re-guide-working-with-textures-images-for-games.-2"><a href="#p539877">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=539877&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=539877&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p539877">#5</a></span> <a href="./viewtopic.php?p=539877&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p539877" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>17 Mar 2016 12:04</p>
<div class="content">
Edited second post, added information about alpha channels and how they affect the game in certain ways.<br />
<br />
Please post your questions, suggestions and feedback!<br />
One of the main reasons i write these is because i want to know what you think!
</div>
<div id="sig539877" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p575743" class="post has-profile bg1">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content575743">
<h3 id="re-guide-working-with-textures-images-for-games.-3"><a href="#p575743">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=575743&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=575743&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575743">#6</a></span> <a href="./viewtopic.php?p=575743&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575743" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>29 May 2016 04:06</p>
<div class="content">
Edited second post.<br />
Added in game examples (bottom of the post) of how different alpha channels affects the visuals on a trailer skin.
</div>
<div id="sig575743" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p575749" class="post has-profile bg2">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=98&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=98_1510261975.png" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=98&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username">ohaha</a>
<strong>Posts:</strong> <a href="./search.php?author_id=98&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">17052</a>
<strong>Joined:</strong> 07 Dec 2012 06:31
<strong>Location:</strong> Watchin' y'all
<strong>Contact:</strong>
<div class="dropdown-container dropdown-left">
<a href="#" class="dropdown-trigger" title="Contact ohaha"><em></em><span class="sr-only">Contact ohaha</span></a>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<div class="dropdown-contents contact-icons">
<div>
<a href="http://forum.scssoft.com" class="last-cell" title="Website"><span class="contact-icon phpbb_website-icon">Website</span></a>
</div>
</div>
</div>
</div>
<div class="postbody">
<div id="post_content575749">
<h3 id="re-guide-working-with-textures-images-for-games.-4"><a href="#p575749">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=575749&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=575749&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575749">#7</a></span> <a href="./viewtopic.php?p=575749&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575749" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=98&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username">ohaha</a></strong> » </span>29 May 2016 05:01</p>
<div class="content">
m8, I can't even...<br />
*runs to get some more coffee*
</div>
<div id="sig575749" class="signature">
Retired, but still loving it.
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p575751" class="post has-profile bg1">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=152039&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=152039_1594959154.png" class="avatar" width="100" height="100" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=152039&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username">Blackspots</a>
<strong>Posts:</strong> <a href="./search.php?author_id=152039&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">7588</a>
<strong>Joined:</strong> 13 Apr 2016 21:57
<strong>Location:</strong> Wichita Falls, TX
<strong>Contact:</strong>
<div class="dropdown-container dropdown-left">
<a href="#" class="dropdown-trigger" title="Contact Blackspots"><em></em><span class="sr-only">Contact Blackspots</span></a>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<div class="dropdown-contents contact-icons">
<div>
<a href="http://twitter.com/ShirBlackspots" class="last-cell" title="Twitter"><span class="contact-icon phpbb_twitter-icon">Twitter</span></a>
</div>
</div>
</div>
</div>
<div class="postbody">
<div id="post_content575751">
<h3 id="re-guide-working-with-textures-images-for-games.-5"><a href="#p575751">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=575751&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=575751&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575751">#8</a></span> <a href="./viewtopic.php?p=575751&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575751" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=152039&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username">Blackspots</a></strong> » </span>29 May 2016 05:07</p>
<div class="content">
This here:
<blockquote>
<div>
Each pixel has a Red, Green and Blue shaded liquid crystal (Or the respectively colored Light Emitting Diodes if you have a LED monitor) which lets through more or less light from the fluorescent light(s) that shine inside your monitor with the brightest white color possible.<br />
Red, Green and Blue will henceforth be referred to as "RGB" for the sake of simplicity.
</div>
</blockquote>
Specifically referring to LED monitors:<br />
<br />
Monitors have two specific types of backlights: CCFL and LED. When a product description is referring to LED, it means it is LED backlit. No (inexpensive) monitor uses LEDs to form a picture. EXCEPTION is OLED, which uses organic LEDs to both produce a picture and light (and as a result, carries a premium price). OTHERWISE, a monitor is always a LCD display, either (mainly) LED backlit (or rarely now) with a CCFL.
</div>
<div id="sig575751" class="signature">
Author: C2C Eastern New Mexico, Texas, Oklahoma and Kansas improvments<br />
<span style="font-size: 85%; line-height: normal">ETS2 Map Combo: <span style="color:#979790">PM, Scandinavian Addon, RusMap, SR, The Great Steppe, PJ Indo Map</span><br />
ATS Map Combo: <span style="color:#979790">Coast to Coast, CanaDream, Tonopah Reworked, US Expansion, Viva Mexico</span></span>
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p575756" class="post has-profile bg2">
<div class="inner">
<div class="avatar-container">

</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=143388&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username">Drive Safely</a>
<strong>Posts:</strong> <a href="./search.php?author_id=143388&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">2694</a>
<strong>Joined:</strong> 20 Jun 2015 06:17
<strong>Contact:</strong>
<div class="dropdown-container dropdown-left">
<a href="#" class="dropdown-trigger" title="Contact Drive Safely"><em></em><span class="sr-only">Contact Drive Safely</span></a>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<div class="dropdown-contents contact-icons">
<div>
<a href="https://worldoftrucks.com/en/profile/2631199" class="last-cell" title="World of Trucks"><span class="contact-icon wotr_profile-icon">World of Trucks</span></a>
</div>
</div>
</div>
</div>
<div class="postbody">
<div id="post_content575756">
<h3 id="re-guide-working-with-textures-images-for-games.-6"><a href="#p575756">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=575756&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=575756&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575756">#9</a></span> <a href="./viewtopic.php?p=575756&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575756" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=143388&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username">Drive Safely</a></strong> » </span>29 May 2016 05:21</p>
<div class="content">
Wow mate. That is a wall of an explanation there. <img src="./images/smilies/icon_e_biggrin.gif" title=":-D" class="smilies" width="15" height="17" alt=":D" /> <img src="./images/smilies/icon_e_biggrin.gif" title=":-D" class="smilies" width="15" height="17" alt=":D" /> And that alpha channel, sheer beauty!<br />
<br />
I don't agree about the user interface of Paint.NET being a con. It is easy and simple to understand given that there's not a lot to look for.<br />
<br />
Adobe Photoshop has a lot of uncolored icons representing tools that it becomes a mess to find the one you're looking for without hovering for the tool tip of each one. It is however a very powerful tool for effects and filters, but not as easy to use compared to Paint.NET when doing a lot of complex editing with layers. I don't have an opinion on which one is better, because I use a combination of both, but it all depends on what you're trying to achieve with an image. If I'm trying to do something that I can't easily do in Paint.NET, I rely on Photoshop.<br />
<br />
However I guess the bias on the advantages/disadvantages more comes from how long experience you have with Adobe Photoshop and Paint.NET. I use Paint.NET more than Photoshop so I'm quite used to it. Just thought I'd share my experience here.
</div>
<div id="sig575756" class="signature">
<a href="https://forum.scssoft.com/viewtopic.php?f=212&amp;t=200919" class="postlink"><img src="https://i.imgur.com/E8FDV03.png" class="postimage" alt="Image" /></a> | <a href="https://forum.scssoft.com/viewtopic.php?f=47&amp;t=198001" class="postlink">My ETS2 screenshots</a> | <a href="https://forum.scssoft.com/viewtopic.php?f=193&amp;t=226775" class="postlink">My ATS screenshots</a>
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div id="p575775" class="post has-profile bg1">
<div class="inner">
<div class="avatar-container">
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="avatar"><embed src="./download/file.php?avatar=12659_1467629158.gif" class="avatar" width="120" height="120" /></a>
</div>
<a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a>
Global moderator
<strong>Posts:</strong> <a href="./search.php?author_id=12659&amp;sr=posts&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738">9535</a>
<strong>Joined:</strong> 24 Apr 2013 18:08
<strong>Location:</strong> Have no fear, i am from the internets!
<div class="postbody">
<div id="post_content575775">
<h3 id="re-guide-working-with-textures-images-for-games.-7"><a href="#p575775">Re: [GUIDE] Working with textures (images) for games.</a></h3>
<ul>
<li><a href="./posting.php?mode=quote&amp;f=172&amp;p=575775&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button button-icon-only" title="Reply with quote"><em></em><span class="sr-only">Quote</span></a></li>
</ul>
<p><span class="posti"><a href="./viewtopic.php?p=575775&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575775">#10</a></span> <a href="./viewtopic.php?p=575775&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738#p575775" class="unread" title="Post"><em></em><span class="sr-only">Post</span></a> <span class="responsive-hide">by <strong><a href="./memberlist.php?mode=viewprofile&amp;u=12659&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="username-coloured">Cadde</a></strong> » </span>29 May 2016 07:09</p>
<div class="content">
<blockquote>
<div>
ShirBlackspots wrote:Monitors have two specific types of backlights ...
</div>
</blockquote>
Indeed, i was referring to LED pixels and/or OLED type displays but when i wrote the guide i didn't bother going into those details. The reason i go into that bit is to give the reader a hardware to software/data example and not going deep on the actual specifics of a monitor's composition and function.<br />
Of course, if the guide was aimed at "what monitor to use" then i would have made the distinction clearer.<br />
<br />
Thanks for the clarification though!<br />

<blockquote>
<div>
Drive Safely wrote:I don't agree about the user interface of Paint.NET being a con. It is easy and simple to understand given that there's not a lot to look for.
</div>
</blockquote>
Easy and simple in my world does not equal easy to use for what i want from an image editor. And to be clear here, these are of course my opinions so there's always the odd "I like it this way and i do things that way" perspective.<br />

<blockquote>
<div>
Adobe Photoshop has a lot of uncolored icons representing tools that it becomes a mess to find the one you're looking for without hovering for the tool tip of each one.
</div>
</blockquote>
I am of the direct opposite opinion. Lots of colorful icons makes it messy for me. I prefer simple shapes that doesn't scream in your face when you look at them. <img src="./images/smilies/icon_e_wink.gif" title=";-)" class="smilies" width="15" height="17" alt=";)" /><br />
I have no problems figuring out what each tool (and their groupings) does. I have rarely found myself hovering for a tooltip and the only ones i have ever needed to look at the tooltip for are...<br />

<ul>
<li>Healing brush and it's grouped items</li>
<li>History brush and it's grouped items</li>
</ul>
And the Dodge, Burn and Sponge tools have bad icons IMHO.<br />
<br />
But other than that... Photoshop's icons are perfect.<br />
And then there's this: <a href="http://forums.getpaint.net/index.php?/topic/32366-paintnet-needs-a-dark-theme/" class="postlink">http://forums.getpaint.net/index.php?/t ... ark-theme/</a><br />
In other words... Paint.net's choice of colorful icons and whatnot makes it less suitable for a dark theme. If i have to use an image editor with a light theme (or a browser, or a coding IDE, or a text editor...) then it's in the bin.<br />

<blockquote>
<div>
It is however a very powerful tool for effects and filters, but not as easy to use compared to Paint.NET when doing a lot of complex editing with layers.
</div>
</blockquote>
Do you have an actual example of something you can do in Paint.net that you can't achieve just as easily in Photoshop?<br />
Meanwhile, i find it extremely difficult to make layer groups in Paint.net. <img src="./images/smilies/icon_e_wink.gif" title=";-)" class="smilies" width="15" height="17" alt=";)" /><br />

<blockquote>
<div>
However I guess the bias on the advantages/disadvantages more comes from how long experience you have with Adobe Photoshop and Paint.NET.
</div>
</blockquote>
Indeed. I started my image editing life with Paintshop Pro but when PSP became... bad... And i saw the power that PS offered, i made the leap over to PS and there were a few things that confused me or annoyed me but overall, the switch was quite pleasant and straightforward.<br />
I can't say i feel the same looking at either Paint.Net nor Gimp. The only reason i have Gimp and Paint.Net is because it lets me see what others might have problems with when working on those editors.<br />
And i stand by my assessment that Paint.Net is just barely worth mentioning when compared to the superior Gimp and even PSP (though it's been a while since i ever used PSP) and not to mention PS.
</div>
<div id="sig575775" class="signature">
<a href="http://forum.scssoft.com/viewtopic.php?f=3&amp;t=26518" class="postlink"><img src="http://i.imgur.com/zHj68Ot.jpg" class="postimage" alt="Image" /></a><strong><span style="color:#00A000">Green text = Moderator action.</span></strong><br />
<a href="http://forum.scssoft.com/viewtopic.php?f=178&amp;t=204525" class="postlink"><img src="http://images.lmfao.se/image/?img=ModsStudioBanner3.jpg" class="postimage" alt="Image" /></a>White text = Opinions and general banter.<br />
PEBCAK errors... PEBCAK errors everywhere! If my life had a log file, it would be filled with PEBCAK...
</div>
</div>
</div>
<div class="back2top">
<a href="#top" class="top" title="Top"><em></em> <span class="sr-only">Top</span></a>
</div>
</div>
</div>
<hr />
<div class="action-bar bar-bottom">
<a href="./posting.php?mode=reply&amp;f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="button" title="Post a reply"><span>Post Reply</span> <em></em></a>
<div class="dropdown-container dropdown-button-control topic-tools">
<span class="button button-secondary dropdown-trigger dropdown-select" title="Topic tools"> <em></em> <span class="caret"><em></em></span> </span>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<ul>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;view=print" title="Print view"><em></em><span>Print view</span></a></li>
</ul>
</div>
</div>
<div class="dropdown-container dropdown-container-left dropdown-button-control sort-tools">
<span class="button button-secondary dropdown-trigger dropdown-select" title="Display and sorting options"> <em></em> <span class="caret"><em></em></span> </span>
<div class="dropdown hidden">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<div class="dropdown-contents">
Display: All posts1 day7 days2 weeks1 month3 months6 months1 year Sort by: AuthorPost timeSubject Direction: AscendingDescending
<hr />
</div>
</div>
</div>
<div class="pagination">
39 posts
<ul>
<li><span>1</span></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=10" class="button">2</a></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=20" class="button">3</a></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=30" class="button">4</a></li>
<li><a href="./viewtopic.php?f=172&amp;t=203355&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738&amp;start=10" class="button button-icon-only"><em></em><span class="sr-only">Next</span></a></li>
</ul>
</div>
</div>
<div class="action-bar actions-jump">
<p><a href="./viewforum.php?f=172&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="left-box arrow-left"><em></em><span>Return to “Modding Guides”</span></a></p>
<div id="jumpbox" class="jumpbox dropdown-container dropdown-container-right dropdown-up dropdown-left dropdown-button-control">
<span class="button button-secondary dropdown-trigger dropdown-select" title="Jump to"> <span>Jump to</span> <span class="caret"><em></em></span> </span>
<div class="dropdown">
<div class="pointer">
<div class="pointer-inner">

</div>
</div>
<ul>
<li><a href="./viewforum.php?f=3&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> Euro Truck Simulator 2</span></a></li>
<li><a href="./viewforum.php?f=169&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Newsletters</span></a></li>
<li><a href="./viewforum.php?f=10&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Announcements</span></a></li>
<li><a href="./viewforum.php?f=41&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   General discussion about the game</span></a></li>
<li><a href="./viewforum.php?f=107&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Experiences with control devices in game</span></a></li>
<li><a href="./viewforum.php?f=108&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Joystick/joypad</span></a></li>
<li><a href="./viewforum.php?f=109&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Steering wheel + pedals</span></a></li>
<li><a href="./viewforum.php?f=110&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Other</span></a></li>
<li><a href="./viewforum.php?f=112&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   What is your favourite online radio station in game?</span></a></li>
<li><a href="./viewforum.php?f=11&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Frequently Asked Questions</span></a></li>
<li><a href="./viewforum.php?f=111&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Help center - player to player</span></a></li>
<li><a href="./viewforum.php?f=8&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Technical Problems</span></a></li>
<li><a href="./viewforum.php?f=9&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Gameplay Questions</span></a></li>
<li><a href="./viewforum.php?f=24&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Mods</span></a></li>
<li><a href="./viewforum.php?f=32&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Maps</span></a></li>
<li><a href="./viewforum.php?f=176&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Map assets</span></a></li>
<li><a href="./viewforum.php?f=31&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Models</span></a></li>
<li><a href="./viewforum.php?f=35&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trucks</span></a></li>
<li><a href="./viewforum.php?f=36&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailers</span></a></li>
<li><a href="./viewforum.php?f=175&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Truck accessories</span></a></li>
<li><a href="./viewforum.php?f=247&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailer accessories</span></a></li>
<li><a href="./viewforum.php?f=177&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Traffic</span></a></li>
<li><a href="./viewforum.php?f=33&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Skins</span></a></li>
<li><a href="./viewforum.php?f=37&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trucks</span></a></li>
<li><a href="./viewforum.php?f=38&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailers</span></a></li>
<li><a href="./viewforum.php?f=211&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Sound</span></a></li>
<li><a href="./viewforum.php?f=123&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Help requests</span></a></li>
<li><a href="./viewforum.php?f=172&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Modding Guides</span></a></li>
<li><a href="./viewforum.php?f=34&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Others</span></a></li>
<li><a href="./viewforum.php?f=39&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Physics</span></a></li>
<li><a href="./viewforum.php?f=42&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Media</span></a></li>
<li><a href="./viewforum.php?f=43&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Real world</span></a></li>
<li><a href="./viewforum.php?f=45&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Photos</span></a></li>
<li><a href="./viewforum.php?f=46&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Videos</span></a></li>
<li><a href="./viewforum.php?f=44&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Game</span></a></li>
<li><a href="./viewforum.php?f=47&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Screenshots</span></a></li>
<li><a href="./viewforum.php?f=48&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Videos</span></a></li>
<li><a href="./viewforum.php?f=5&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Feature Wishlists and Suggestions</span></a></li>
<li><a href="./viewforum.php?f=6&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Game Localization</span></a></li>
<li><a href="./viewforum.php?f=61&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Wrong translations</span></a></li>
<li><a href="./viewforum.php?f=62&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Basque</span></a></li>
<li><a href="./viewforum.php?f=63&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bulgarian (Bulgaria)</span></a></li>
<li><a href="./viewforum.php?f=64&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Chinese (China)</span></a></li>
<li><a href="./viewforum.php?f=65&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Croatian (Croatia)</span></a></li>
<li><a href="./viewforum.php?f=66&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Czech (Czech Republic)</span></a></li>
<li><a href="./viewforum.php?f=67&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Danish</span></a></li>
<li><a href="./viewforum.php?f=68&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Dutch</span></a></li>
<li><a href="./viewforum.php?f=265&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   English (UK)</span></a></li>
<li><a href="./viewforum.php?f=266&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   English (US)</span></a></li>
<li><a href="./viewforum.php?f=69&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Estonian (Estonia)</span></a></li>
<li><a href="./viewforum.php?f=70&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Finnish</span></a></li>
<li><a href="./viewforum.php?f=71&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   French</span></a></li>
<li><a href="./viewforum.php?f=72&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   German</span></a></li>
<li><a href="./viewforum.php?f=73&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Greek languages</span></a></li>
<li><a href="./viewforum.php?f=74&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Hungarian (Hungary)</span></a></li>
<li><a href="./viewforum.php?f=75&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Italian</span></a></li>
<li><a href="./viewforum.php?f=76&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Japanese (Japan)</span></a></li>
<li><a href="./viewforum.php?f=77&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Lithuanian</span></a></li>
<li><a href="./viewforum.php?f=78&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Norwegian</span></a></li>
<li><a href="./viewforum.php?f=79&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Polish (Poland)</span></a></li>
<li><a href="./viewforum.php?f=81&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Portuguese (Portugal)</span></a></li>
<li><a href="./viewforum.php?f=80&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Portuguese (Brazil)</span></a></li>
<li><a href="./viewforum.php?f=82&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Romanian</span></a></li>
<li><a href="./viewforum.php?f=83&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Russian</span></a></li>
<li><a href="./viewforum.php?f=84&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Serbian</span></a></li>
<li><a href="./viewforum.php?f=85&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Serbian (Cyrillic)</span></a></li>
<li><a href="./viewforum.php?f=86&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Silesian</span></a></li>
<li><a href="./viewforum.php?f=87&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Slovak (Slovakia)</span></a></li>
<li><a href="./viewforum.php?f=88&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Slovenian (Slovenia)</span></a></li>
<li><a href="./viewforum.php?f=89&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Spanish</span></a></li>
<li><a href="./viewforum.php?f=90&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Turkish (Turkey)</span></a></li>
<li><a href="./viewforum.php?f=91&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Ukrainian</span></a></li>
<li><a href="./viewforum.php?f=92&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Vietnamese</span></a></li>
<li><a href="./viewforum.php?f=93&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Afrikaans (South Africa) - not finished</span></a></li>
<li><a href="./viewforum.php?f=94&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bosnian - not finished</span></a></li>
<li><a href="./viewforum.php?f=95&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Catalan - not finished</span></a></li>
<li><a href="./viewforum.php?f=96&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Chinese (Taiwan) - not finished</span></a></li>
<li><a href="./viewforum.php?f=97&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Dutch (Belgium) - not finished</span></a></li>
<li><a href="./viewforum.php?f=98&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Galician - not finished</span></a></li>
<li><a href="./viewforum.php?f=99&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Georgian - not finished</span></a></li>
<li><a href="./viewforum.php?f=100&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Korean - not finished</span></a></li>
<li><a href="./viewforum.php?f=101&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Latvian - not finished</span></a></li>
<li><a href="./viewforum.php?f=102&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Norwegian Nynorsk - not finished</span></a></li>
<li><a href="./viewforum.php?f=103&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Spanish (Latin America and the Caribbean) - not finished</span></a></li>
<li><a href="./viewforum.php?f=104&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Swedish - not finished</span></a></li>
<li><a href="./viewforum.php?f=40&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Bugs</span></a></li>
<li><a href="./viewforum.php?f=275&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.38</span></a></li>
<li><a href="./viewforum.php?f=272&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.37</span></a></li>
<li><a href="./viewforum.php?f=268&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.36</span></a></li>
<li><a href="./viewforum.php?f=264&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.35</span></a></li>
<li><a href="./viewforum.php?f=261&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.34</span></a></li>
<li><a href="./viewforum.php?f=238&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.33</span></a></li>
<li><a href="./viewforum.php?f=221&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs Archive (1.1 - 1.32)</span></a></li>
<li><a href="./viewforum.php?f=113&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   bugs 1.3.0</span></a></li>
<li><a href="./viewforum.php?f=124&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   bugs 1.4.1</span></a></li>
<li><a href="./viewforum.php?f=125&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4.3</span></a></li>
<li><a href="./viewforum.php?f=126&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4.4</span></a></li>
<li><a href="./viewforum.php?f=127&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4.5</span></a></li>
<li><a href="./viewforum.php?f=128&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4.6</span></a></li>
<li><a href="./viewforum.php?f=129&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4.8</span></a></li>
<li><a href="./viewforum.php?f=130&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4.12</span></a></li>
<li><a href="./viewforum.php?f=131&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.5.2</span></a></li>
<li><a href="./viewforum.php?f=132&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.6.0</span></a></li>
<li><a href="./viewforum.php?f=133&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.6.1</span></a></li>
<li><a href="./viewforum.php?f=136&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.7</span></a></li>
<li><a href="./viewforum.php?f=140&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.7.1</span></a></li>
<li><a href="./viewforum.php?f=141&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.7.2</span></a></li>
<li><a href="./viewforum.php?f=142&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.8</span></a></li>
<li><a href="./viewforum.php?f=143&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.9</span></a></li>
<li><a href="./viewforum.php?f=146&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.10</span></a></li>
<li><a href="./viewforum.php?f=147&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.11</span></a></li>
<li><a href="./viewforum.php?f=148&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.12</span></a></li>
<li><a href="./viewforum.php?f=149&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.13</span></a></li>
<li><a href="./viewforum.php?f=151&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.14</span></a></li>
<li><a href="./viewforum.php?f=153&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.15</span></a></li>
<li><a href="./viewforum.php?f=157&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.16</span></a></li>
<li><a href="./viewforum.php?f=166&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.17</span></a></li>
<li><a href="./viewforum.php?f=167&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.17 Scandinavia</span></a></li>
<li><a href="./viewforum.php?f=168&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.18</span></a></li>
<li><a href="./viewforum.php?f=170&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.19</span></a></li>
<li><a href="./viewforum.php?f=171&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.20</span></a></li>
<li><a href="./viewforum.php?f=173&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.21</span></a></li>
<li><a href="./viewforum.php?f=174&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.22</span></a></li>
<li><a href="./viewforum.php?f=209&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.23</span></a></li>
<li><a href="./viewforum.php?f=215&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.24</span></a></li>
<li><a href="./viewforum.php?f=218&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.25</span></a></li>
<li><a href="./viewforum.php?f=220&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.26</span></a></li>
<li><a href="./viewforum.php?f=225&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.27</span></a></li>
<li><a href="./viewforum.php?f=228&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.28</span></a></li>
<li><a href="./viewforum.php?f=230&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.30</span></a></li>
<li><a href="./viewforum.php?f=234&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.31</span></a></li>
<li><a href="./viewforum.php?f=235&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.32</span></a></li>
<li><a href="./viewforum.php?f=60&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Off topic and other voices</span></a></li>
<li><a href="./viewforum.php?f=119&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Linux Beta Testing</span></a></li>
<li><a href="./viewforum.php?f=154&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Mac OS Beta Testing</span></a></li>
<li><a href="./viewforum.php?f=155&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs</span></a></li>
<li><a href="./viewforum.php?f=156&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Suggestions</span></a></li>
<li><a href="./viewforum.php?f=135&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Vanilla Gamers</span></a></li>
<li><a href="./viewforum.php?f=122&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> American Truck Simulator</span></a></li>
<li><a href="./viewforum.php?f=214&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Announcements</span></a></li>
<li><a href="./viewforum.php?f=178&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   General discussion about the game</span></a></li>
<li><a href="./viewforum.php?f=179&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Frequently Asked Question</span></a></li>
<li><a href="./viewforum.php?f=180&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Help center - player to player</span></a></li>
<li><a href="./viewforum.php?f=181&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Technical Problems</span></a></li>
<li><a href="./viewforum.php?f=182&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Gameplay Questions</span></a></li>
<li><a href="./viewforum.php?f=183&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Mods</span></a></li>
<li><a href="./viewforum.php?f=194&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Maps</span></a></li>
<li><a href="./viewforum.php?f=195&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Map assets</span></a></li>
<li><a href="./viewforum.php?f=196&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Models</span></a></li>
<li><a href="./viewforum.php?f=207&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trucks</span></a></li>
<li><a href="./viewforum.php?f=208&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailers</span></a></li>
<li><a href="./viewforum.php?f=197&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Truck accessories</span></a></li>
<li><a href="./viewforum.php?f=248&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailer accessories</span></a></li>
<li><a href="./viewforum.php?f=198&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Traffic</span></a></li>
<li><a href="./viewforum.php?f=199&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Skins</span></a></li>
<li><a href="./viewforum.php?f=212&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Sound</span></a></li>
<li><a href="./viewforum.php?f=200&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Help requests</span></a></li>
<li><a href="./viewforum.php?f=201&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Modding Guides</span></a></li>
<li><a href="./viewforum.php?f=202&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Others</span></a></li>
<li><a href="./viewforum.php?f=273&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Physics</span></a></li>
<li><a href="./viewforum.php?f=184&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Media</span></a></li>
<li><a href="./viewforum.php?f=192&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Real world</span></a></li>
<li><a href="./viewforum.php?f=193&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Game</span></a></li>
<li><a href="./viewforum.php?f=185&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Feature Wishlist and Suggestions</span></a></li>
<li><a href="./viewforum.php?f=186&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Game Localization</span></a></li>
<li><a href="./viewforum.php?f=187&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Bugs</span></a></li>
<li><a href="./viewforum.php?f=274&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.38</span></a></li>
<li><a href="./viewforum.php?f=271&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.37</span></a></li>
<li><a href="./viewforum.php?f=267&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.36</span></a></li>
<li><a href="./viewforum.php?f=263&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.35</span></a></li>
<li><a href="./viewforum.php?f=260&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.34</span></a></li>
<li><a href="./viewforum.php?f=246&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.33</span></a></li>
<li><a href="./viewforum.php?f=226&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs Archive (1.0 - 1.32)</span></a></li>
<li><a href="./viewforum.php?f=203&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.0</span></a></li>
<li><a href="./viewforum.php?f=206&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.1</span></a></li>
<li><a href="./viewforum.php?f=210&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.2</span></a></li>
<li><a href="./viewforum.php?f=216&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.3</span></a></li>
<li><a href="./viewforum.php?f=217&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.4</span></a></li>
<li><a href="./viewforum.php?f=222&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.5</span></a></li>
<li><a href="./viewforum.php?f=224&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.6</span></a></li>
<li><a href="./viewforum.php?f=227&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.28</span></a></li>
<li><a href="./viewforum.php?f=229&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.29</span></a></li>
<li><a href="./viewforum.php?f=232&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.30</span></a></li>
<li><a href="./viewforum.php?f=233&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.31</span></a></li>
<li><a href="./viewforum.php?f=236&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs 1.32</span></a></li>
<li><a href="./viewforum.php?f=188&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Off topic and other voices</span></a></li>
<li><a href="./viewforum.php?f=189&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Linux Beta Testing</span></a></li>
<li><a href="./viewforum.php?f=190&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Mac OS Beta Testing</span></a></li>
<li><a href="./viewforum.php?f=191&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Vanilla Gamers</span></a></li>
<li><a href="./viewforum.php?f=7&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> Older SCS Truck &amp; Bus Games</span></a></li>
<li><a href="./viewforum.php?f=12&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Hard Truck: 18 Wheels of Steel</span></a></li>
<li><a href="./viewforum.php?f=13&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: Across America</span></a></li>
<li><a href="./viewforum.php?f=14&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: Pedal to the Metal</span></a></li>
<li><a href="./viewforum.php?f=15&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: Convoy</span></a></li>
<li><a href="./viewforum.php?f=16&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: Haulin'</span></a></li>
<li><a href="./viewforum.php?f=17&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: American Long Haul</span></a></li>
<li><a href="./viewforum.php?f=18&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: Extreme Trucker</span></a></li>
<li><a href="./viewforum.php?f=19&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   18 Wheels of Steel: Extreme Trucker 2</span></a></li>
<li><a href="./viewforum.php?f=20&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Euro Truck Simulator</span></a></li>
<li><a href="./viewforum.php?f=21&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   German Truck Simulator</span></a></li>
<li><a href="./viewforum.php?f=22&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   UK Truck Simulator</span></a></li>
<li><a href="./viewforum.php?f=29&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Trucks &amp; Trailers</span></a></li>
<li><a href="./viewforum.php?f=23&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Bus Driver</span></a></li>
<li><a href="./viewforum.php?f=4&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   SCANIA Truck Driving Simulator</span></a></li>
<li><a href="./viewforum.php?f=49&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Mods</span></a></li>
<li><a href="./viewforum.php?f=52&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Maps</span></a></li>
<li><a href="./viewforum.php?f=53&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Models</span></a></li>
<li><a href="./viewforum.php?f=56&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trucks</span></a></li>
<li><a href="./viewforum.php?f=57&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailers</span></a></li>
<li><a href="./viewforum.php?f=54&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Skins</span></a></li>
<li><a href="./viewforum.php?f=58&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trucks</span></a></li>
<li><a href="./viewforum.php?f=59&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Trailers</span></a></li>
<li><a href="./viewforum.php?f=55&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span><span class="spacer"></span> <span>↳   Others</span></a></li>
<li><a href="./viewforum.php?f=50&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Media</span></a></li>
<li><a href="./viewforum.php?f=51&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span><span class="spacer"></span> <span>↳   Bugs</span></a></li>
<li><a href="./viewforum.php?f=25&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> Older SCS Hunting Games</span></a></li>
<li><a href="./viewforum.php?f=26&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Hunting Unlimited Series</span></a></li>
<li><a href="./viewforum.php?f=27&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Deer Drive</span></a></li>
<li><a href="./viewforum.php?f=28&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> SCS Site</span></a></li>
<li><a href="./viewforum.php?f=134&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> WORLD OF TRUCKS website</span></a></li>
<li><a href="./viewforum.php?f=237&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Bugs (1.32 Open Beta)</span></a></li>
<li><a href="./viewforum.php?f=137&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> Public research</span></a></li>
<li><a href="./viewforum.php?f=139&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   American Truck Simulator</span></a></li>
<li><a href="./viewforum.php?f=249&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Euro Truck Simulator 2</span></a></li>
<li><a href="./viewforum.php?f=152&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   ETS2 - dashboards at night</span></a></li>
<li><a href="./viewforum.php?f=159&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-forum-link"><span> Blender Tools</span></a></li>
<li><a href="./viewforum.php?f=160&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   General discussion</span></a></li>
<li><a href="./viewforum.php?f=161&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Frequently Asked Question (FAQ)</span></a></li>
<li><a href="./viewforum.php?f=162&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   User Tutorials &amp; Tools</span></a></li>
<li><a href="./viewforum.php?f=163&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738" class="jumpbox-sub-link"><span class="spacer"></span> <span>↳   Bugs</span></a></li>
</ul>
</div>
</div>
</div>
<section id="who-is-online" class="stat-block online-list">
<h3>Who is online</h3>
<p>Users browsing this forum: No registered users and 0 guests</p>
</section>
</div>
<div id="page-footer" class="page-footer" role="contentinfo">
<div class="navbar" role="navigation">
<div class="inner">
<ul>
<li><span class="crumb"><a href="./index.php?sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span>Board index</span></a></span><span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope="" data-forum-id="3"><a href="./viewforum.php?f=3&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><span itemprop="title">Euro Truck Simulator 2</span></a></span><span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope="" data-forum-id="24"><a href="./viewforum.php?f=24&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><span itemprop="title">Mods</span></a></span><span class="crumb" itemtype="http://data-vocabulary.org/Breadcrumb" itemscope="" data-forum-id="172"><a href="./viewforum.php?f=172&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><span itemprop="title">Modding Guides</span></a></span></li>
<li>All times are <span title="UTC">UTC</span></li>
<li><a href="./ucp.php?mode=delete_cookies&amp;sid=44d2fad6d1d4c993fe7d35a9e2e3a738"><em></em><span>Delete cookies</span></a></li>
</ul>
</div>
</div>
<div class="copyright">
<a href="https://github.com/SCSSoftware/phpbb-dark-subsilver2-theme">Dark subsilver2 theme</a> is based on <a href="http://tricolor.x-tk.ru/">forum tricolor</a>'s version. Powered by <a href="https://www.phpbb.com/">phpBB</a>® Forum Software © phpBB Limited
</div>
<div id="darkenwrapper" class="darkenwrapper" data-ajax-error-title="AJAX error" data-ajax-error-text="Something went wrong when processing your request." data-ajax-error-text-abort="User aborted request." data-ajax-error-text-timeout="Your request timed out; please try again." data-ajax-error-text-parsererror="Something went wrong with the request and the server returned an invalid reply.">
<div id="darken" class="darken">
 
</div>
</div>
<div id="phpbb_alert" class="phpbb_alert" data-l-err="Error" data-l-timeout-processing-req="Request timed out.">
<a href="#" class="alert_close"><em></em></a>
<h3 class="alert_title" id="section"> </h3>
</div>
<div id="phpbb_confirm" class="phpbb_alert">
<a href="#" class="alert_close"><em></em></a>
<div class="alert_text">

</div>
</div>
</div>
</div>
<div>
<span id="bottom" class="anchor"></span>
</div>
</body>
</html>
