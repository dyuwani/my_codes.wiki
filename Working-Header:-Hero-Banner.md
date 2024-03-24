**HERO.BLADE.PHP**
`<div class="site-wrap">
    <div class="site-mobile-menu">
        <div class="site-mobile-menu-header">
            <div class="site-mobile-menu-close mt-3">
                <span class="icon-close2 js-menu-toggle"></span>
            </div>
        </div>
        <div class="site-mobile-menu-body"></div>
    </div>
    <div id="app" class="site-blocks-cover" data-aos="fade" data-stellar-background-ratio="0.5">
        <video autoplay loop muted playsinline id="bg-video" style="pointer-events: none;" class="hero-video">
            <source src="external/images/hero.mp4" type="video/mp4">
        </video>
        <div class="container">
            <div class="row align-items-center">
                <div class="col-12 text-center" data-aos="fade">
                    <h1 class="display-4">Hire the best freelancers</h1>
                    <h1 class="display-4">for any job, online.</h1>
                    <h2 class="lead">EFFICIENCY ELEVATED: OUR STAFF YOUR SUCCESS</h2>
                </div>
            </div>
        </div>
    </div>
</div>
`

**CSS**
`.site-blocks-cover {
    position: relative;
    width: 100%;
    height: 100vh;
    overflow: hidden; /* Ensure video does not overflow the container */
}

#bg-video {
    position: absolute;
    top: 80%; /* Adjust vertical positioning */
    left: 50%;
    transform: translate(-50%, -50%); /* Center the video horizontally and vertically */
    min-width: 100%; /* Ensure video covers the entire container */
    min-height: 100%;
    width: auto;
    height: auto;
    z-index: -1;
}
.site-blocks-cover h1,
.site-blocks-cover h2 {
    text-align: left; /* Align headings to the left */
    margin: 0; /* Remove default margin */
}
`