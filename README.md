<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Virus Information Guide</title>

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" integrity="sha384-JcKb8q3iqJ61gNV9KGb8thSsNjpSL0n8PARn9HuZOnIxN0hoP+VmmDGMN5t9UJ0Z" crossorigin="anonymous" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" integrity="sha512-SnH5WK+bZxgPHs44uWIX+LLMDJd/r+wa7S0d+6fB4G5Nf+r5y5l5W5x/5K6E5X/5K6E5X/5J7C7T7R7A7V7R7A7V7R7A7V7R7A7V7R7A==" crossorigin="anonymous" referrerpolicy="no-referrer" />
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js" integrity="sha384-9/reFTGAW83EW2RDu2S0VKaIzap3H66lZH81PoYlFhbG+6BZp6Gniu735Sk7lN" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js" integrity="sha384-B4gt1jrGC7Jh4AgTPSdUtOBvfO8shuf57BaghqFfPlYxofvL8/KUEfYiJOMM+rV" crossorigin="anonymous"></script>

    <style>
        /* BASE STYLES */
        :root {
            --primary-color: #00AEEF;
            --secondary-color: #1a237e;
            --accent-color: #dc3545;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f8f9fa;
        }

        .section-container,
        .detailed-Explaination-bg-container {
            transition: opacity 0.5s ease-out, transform 0.5s ease-out;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 30px 15px;
            width: 100%;
        }

        /* ANIMATIONS */
        @keyframes fadeInSlideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes titleZoomIn {
            from {
                opacity: 0;
                transform: scale(0.9);
            }

            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        @keyframes headerPulse {
            0% {
                text-shadow: 0 0 5px rgba(255, 255, 255, 0.5);
            }

            50% {
                text-shadow: 0 0 20px #ffffff;
            }

            100% {
                text-shadow: 0 0 5px rgba(255, 255, 255, 0.5);
            }
        }

        @keyframes cardEntrance {
            from {
                opacity: 0;
                transform: translateX(50px) rotateX(10deg);
                filter: blur(5px);
            }

            to {
                opacity: 1;
                transform: translateX(0) rotateX(0);
                filter: blur(0);
            }
        }

        /* FRONTPAGE STYLES */
        #frontpage {
            background: linear-gradient(135deg, #00AEEF, #1a237e);
            background-size: cover;
            background-position: center;
            color: white;
        }

        #frontpage .btn-animated {
            background-color: white;
            color: var(--secondary-color);
            border-color: white;
            font-weight: 700;
        }

        #frontpage .btn-animated:hover {
            background-color: #f0f0f0;
            color: var(--primary-color);
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
        }

        /* MENU PAGE STYLES (The Blue Page) */
        #menupage {
            background-color: var(--primary-color);
            background: linear-gradient(180deg, #00AEEF 0%, #0095cc 100%);
            color: white;
        }

        .txt {
            color: white;
            font-weight: 700;
            font-size: 3.5rem;
            text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.3);
            margin-bottom: 1.5rem;
            animation: titleZoomIn 1s ease-out 0.2s backwards;
        }

        .para {
            max-width: 600px;
            text-align: center;
            margin-bottom: 2.5rem;
            color: white;
            font-size: 1.2rem;
            font-weight: 300;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.2);
            animation: fadeInSlideUp 0.8s ease-out 0.5s backwards;
        }

        /* BUTTON STYLES */
        .btn-animated {
            position: relative;
            overflow: hidden;
            z-index: 1;
            transition: transform 0.2s ease-in-out, box-shadow 0.3s;
        }

        .btn-animated:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
        }

        /* LIST/PREVENTION PAGE STYLES */
        #nextpage .bg,
        #prevention-page .bg {
            background-color: var(--secondary-color);
            padding: 60px 0;
            width: 100%;
            min-height: 100vh;
        }

        .head {
            font-size: 2.5rem;
            color: #ffffff;
            font-weight: 700;
            text-align: center;
            margin-bottom: 40px;
            animation: titleZoomIn 0.8s ease-out backwards, headerPulse 3s infinite alternate ease-in-out 1s;
        }

        .card {
            border: none;
            border-radius: 12px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.35);
        }

        .card-img-top,
        .img1 {
            height: 200px;
            object-fit: cover;
            width: 100%;
        }

        .button {
            background-color: var(--primary-color);
            color: white;
            font-weight: 600;
            border: none;
            border-radius: 0 0 12px 12px;
            padding: 12px 15px;
            width: 100%;
            cursor: pointer;
            transition: background-color 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .button:hover {
            background-color: #008ccf;
        }

        .card-body {
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .card-body h5 {
            padding: 15px 15px 0 15px;
            font-weight: 700;
            color: #333;
        }

        .card-body p {
            padding: 0 15px 15px 15px;
            color: #555;
        }

        /* ANIMATION STAGGERING */
        .animated-card {
            opacity: 0;
            animation: fadeInSlideUp 0.6s ease-out forwards;
        }

        .animated-card:nth-child(1) {
            animation-delay: 0.2s;
        }

        .animated-card:nth-child(2) {
            animation-delay: 0.4s;
        }

        .animated-card:nth-child(3) {
            animation-delay: 0.6s;
        }

        /* DELAYS for the additional prevention cards */
        .animated-card:nth-child(4) {
            animation-delay: 0.8s;
        }

        .animated-card:nth-child(5) {
            animation-delay: 1.0s;
        }

        .animated-card:nth-child(6) {
            animation-delay: 1.2s;
        }

        /* DETAIL PAGE STYLES */
        .detailed-Explaination-bg-container {
            background-attachment: fixed;
            background-size: cover;
            background-position: center;
            transition: background-position 0.5s ease-out;
        }

        /* Background Images */
        #blackdeath-detail {
            background-image: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)), url('https://cdn.britannica.com/70/226470-138-F1C63B51/what-was-Black-Death-pandemic.jpg');
        }

        #spanishflu-detail {
            background-image: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)), url('https://www.hud.ac.uk/media/assets/photo/news/2018/september/09-doyle-main.jpg');
        }

        #smallpox-detail {
            background-image: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)), url('https://ssl.adam.com/graphics/images/en/19059.jpg');
        }

        #covid19-detail {
            background-image: linear-gradient(rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.8)), url('https://ichef.bbci.co.uk/live-experience/cps/1024/cpsprodpb/3FEC/production/_111446361_cvni.jpg');
        }


        .detailed-view-card-container {
            animation: cardEntrance 0.7s ease-out 0.3s backwards;
            background-color: rgba(255, 255, 255, 0.98);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
            color: #343a40;
            max-width: 850px;
            width: 100%;
            margin-top: 50px;
            margin-bottom: 50px;
            z-index: 2;
        }

        .detailed-Explaination-heading {
            color: white;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
            margin-bottom: 20px;
        }

        /* CAROUSEL STYLES */
        .carousel-inner {
            border-radius: 10px;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
        }

        .carousel-img-custom {
            height: 350px;
            width: 100%;
            object-fit: cover;
        }

        /* LINK STYLING */
        .video-link-container {
            background-color: #FFFFFF;
            padding: 12px;
            border-radius: 8px;
            border-left: 4px solid #c4302b;
            /* Youtube Red */
            text-align: center;
            margin-top: 20px;
            transition: background-color 0.3s;
        }

        .video-link-container:hover {
            background-color: #e9ecef;
        }

        @media (max-width: 768px) {
            .txt {
                font-size: 2.5rem;
            }

            .head {
                font-size: 2rem;
            }

            .carousel-img-custom {
                height: 200px;
            }
        }
    </style>
</head>

<body>

    <script>
        function displayPage(pageId) {
            const allPages = ['frontpage', 'menupage', 'nextpage', 'prevention-page', 'blackdeath-detail', 'spanishflu-detail', 'smallpox-detail', 'covid19-detail'];

            allPages.forEach(id => {
                const page = document.getElementById(id);
                if (page) {
                    page.classList.add('d-none');
                    page.style.opacity = '';
                    page.style.transform = '';
                }
            });

            const targetPage = document.getElementById(pageId);
            if (targetPage) {
                targetPage.style.opacity = '0';
                targetPage.style.transform = 'translateY(20px)';
                targetPage.classList.remove('d-none');

                setTimeout(() => {
                    targetPage.style.opacity = '1';
                    targetPage.style.transform = 'translateY(0)';

                    // Reset animations for lists
                    if (pageId === 'nextpage' || pageId === 'prevention-page' || pageId === 'menupage') {
                        const cards = targetPage.querySelectorAll('.animated-card');
                        cards.forEach(card => {
                            card.style.animation = 'none';
                            void card.offsetWidth;
                            card.style.animation = '';
                        });
                    }
                }, 10);
                window.scrollTo(0, 0);
            }
        }

        document.addEventListener('DOMContentLoaded', () => {
            displayPage('frontpage');
        });

        document.addEventListener('scroll', () => {
            const detailPages = ['blackdeath-detail', 'spanishflu-detail', 'smallpox-detail', 'covid19-detail'];
            detailPages.forEach(pageId => {
                const page = document.getElementById(pageId);
                if (page && !page.classList.contains('d-none')) {
                    const scrollY = window.scrollY;
                    page.style.backgroundPositionY = `calc(50% + ${scrollY * 0.2}px)`;
                }
            });
        });
    </script>

    <div id="frontpage" class="section-container">
        <div class="frontpage-content d-flex flex-column justify-content-center align-items-center text-center">
            <h1 class="txt">Virus Guide</h1>
            <p class="para">A biological virus is a submicroscopic infectious agent that can replicate only inside the living cells of an organism.</p>
            <button class="btn btn-lg btn-animated" onclick="displayPage('menupage')">
                Get Started
            </button>
        </div>
    </div>

    <div id="menupage" class="section-container d-none">
        <div class="container">
            <h1 class="head">What would you like to learn?</h1>

            <div class="row justify-content-center">
                <div class="col-12 col-md-6 mb-4 animated-card">
                    <div class="card h-100">
                        <img src="https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=800&q=80" class="img1" alt="Types of Viruses">
                        <div class="card-body p-0">
                            <h5 class="h">Types of Viruses</h5>
                            <p class="p1">Explore the most devastating viruses in human history, from the Black Death to COVID-19.</p>
                            <button class="button btn-animated" onclick="displayPage('nextpage')">Let's Explore</button>
                        </div>
                    </div>
                </div>

                <div class="col-12 col-md-6 mb-4 animated-card">
                    <div class="card h-100">
                        <img src="https://images.unsplash.com/photo-1584515933487-779824d29309?auto=format&fit=crop&w=800&q=80" class="img1" alt="Prevention">
                        <div class="card-body p-0">
                            <h5 class="h">How to get Rid of Virus</h5>
                            <p class="p1">Discover essential hygiene practices, safety measures, and tips to protect yourself and others.</p>
                            <button class="button btn-animated" onclick="displayPage('prevention-page')">
                                <i class="fa-solid fa-shield-halved"></i> Let's Explore
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <div class="row mt-4">
                <div class="col-12 d-flex justify-content-center">
                    <button class="btn btn-primary btn-lg btn-animated" onclick="displayPage('frontpage')">
                        Go Back Home
                    </button>
                </div>
            </div>
        </div>
    </div>

    <div id="nextpage" class="section-container p-0 d-none">
        <div class="bg">
            <div class="container">
                <h1 class="head">Types of Viruses</h1>

                <div class="row">
                    <div class="col-12 col-md-6 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://cdn.britannica.com/70/226470-138-F1C63B51/what-was-Black-Death-pandemic.jpg" class="img1" alt="Black Death" onerror="this.src='https://placehold.co/400x200/5E548E/ffffff?text=Black+Death'">
                            <div class="card-body p-0">
                                <h5 class="h">The Black Death</h5>
                                <p class="p1">The Black Death was the most devastating pandemic recorded in human history.</p>
                                <button class="button btn-animated" onclick="displayPage('blackdeath-detail')">Let's Explore</button>
                            </div>
                        </div>
                    </div>
                    <div class="col-12 col-md-6 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://www.hud.ac.uk/media/assets/photo/news/2018/september/09-doyle-main.jpg" class="img1" alt="Spanish Flu" onerror="this.src='https://placehold.co/400x200/9A031E/ffffff?text=Spanish+Flu'">
                            <div class="card-body p-0">
                                <h5 class="h">1918 "Spanish" Flu</h5>
                                <p class="p1">The 1918–1920 Influenza Pandemic was the most severe pandemic in recent history.</p>
                                <button class="button btn-animated" onclick="displayPage('spanishflu-detail')">Let's Explore</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="row">
                    <div class="col-12 col-md-6 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://ssl.adam.com/graphics/images/en/19059.jpg" class="img1" alt="Smallpox" onerror="this.src='https://placehold.co/400x200/003049/ffffff?text=Smallpox'">
                            <div class="card-body p-0">
                                <h5 class="h">Smallpox</h5>
                                <p class="p1">Smallpox was one of the most devastating diseases in human history.</p>
                                <button class="button btn-animated" onclick="displayPage('smallpox-detail')">Let's Explore</button>
                            </div>
                        </div>
                    </div>
                    <div class="col-12 col-md-6 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://ichef.bbci.co.uk/live-experience/cps/1024/cpsprodpb/3FEC/production/_111446361_cvni.jpg" class="img1" alt="Covid 19" onerror="this.src='https://placehold.co/400x200/F77F00/ffffff?text=COVID-19'">
                            <div class="card-body p-0">
                                <h5 class="h">Covid-19</h5>
                                <p class="p1">COVID-19 is the illness that defined the early 2020s.</p>
                                <button class="button btn-animated" onclick="displayPage('covid19-detail')">Let's Explore</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="row mt-4">
                    <div class="col-12 d-flex justify-content-center">
                        <button class="btn btn-primary btn-lg btn-animated" onclick="displayPage('menupage')">
                            Go Back to Menu
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="prevention-page" class="section-container p-0 d-none">
        <div class="bg">
            <div class="container">
                <h1 class="head">How to Boost Immunity</h1>

                <div class="row">
                    <div class="col-12 col-md-4 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://www.froedtert.com/sites/default/files/image/2020-11/how-to-wear-face-mask-right-way.jpg" class="img1" alt="Wear a Mask">
                            <div class="card-body p-0">
                                <h5 class="h">Wear a Mask</h5>
                                <p class="p1">Masks help contain respiratory droplets and prevent inhaling others' droplets.</p>
                            </div>
                        </div>
                    </div>
                    <div class="col-12 col-md-4 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://newsnetwork.mayoclinic.org/n7-mcnn/7bcc9724adf7b803/uploads/2020/08/a-young-white-child-with-soapy-hands-washing-them-under-a-faucet-with-running-water-16x9-1.jpg" class="img1" alt="Wash Hands">
                            <div class="card-body p-0">
                                <h5 class="h">Sanitize Hands</h5>
                                <p class="p1">Wash hands frequently with soap or use alcohol-based sanitizer to kill germs.</p>
                            </div>
                        </div>
                    </div>
                    <div class="col-12 col-md-4 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://as1.ftcdn.net/v2/jpg/03/34/30/16/1000_F_334301635_wOt1GQS9Ft3YliUTS7HTFOe7kYJg7jhu.jpg" class="img1" alt="Social Distance">
                            <div class="card-body p-0">
                                <h5 class="h">Social Distancing</h5>
                                <p class="p1">Maintain a safe distance from others to reduce transmission risk in crowds.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="row">
                    <div class="col-12 col-md-4 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=800&q=80" class="img1" alt="Healthy Diet">
                            <div class="card-body p-0">
                                <h5 class="h">Healthy Diet</h5>
                                <p class="p1">Eat immune-boosting foods like citrus fruits, leafy greens, and nuts to strengthen natural defenses.</p>
                            </div>
                        </div>
                    </div>
                    <div class="col-12 col-md-4 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://www.bristol.ac.uk/media-library/sites/news/2022/november/sleep2-article.jpg" class="img1" alt="Proper Sleep">
                            <div class="card-body p-0">
                                <h5 class="h">Proper Sleep</h5>
                                <p class="p1">Aim for 7-9 hours of sleep. Rest allows the body to repair cells and produce infection-fighting antibodies.</p>
                            </div>
                        </div>
                    </div>
                    <div class="col-12 col-md-4 mb-4 animated-card">
                        <div class="card h-100">
                            <img src="https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?auto=format&fit=crop&w=800&q=80" class="img1" alt="Regular Exercise">
                            <div class="card-body p-0">
                                <h5 class="h">Regular Exercise</h5>
                                <p class="p1">Moderate exercise boosts blood flow and mobilizes white blood cells to detect illnesses earlier.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="row mt-4">
                    <div class="col-12 d-flex justify-content-center">
                        <button class="btn btn-primary btn-lg btn-animated" onclick="displayPage('menupage')">
                            Go Back to Menu
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="blackdeath-detail" class="detailed-Explaination-bg-container d-none">
        <h1 class="detailed-Explaination-heading">Detailed Explanation</h1>
        <div class="detailed-view-card-container">
            <h1 class="detailed-Explaination-card-heading mb-3">The Black Death Plague (1347–1351)</h1>
            <div id="carouselBlackDeath" class="carousel slide" data-ride="carousel">
                <ol class="carousel-indicators">
                    <li data-target="#carouselBlackDeath" data-slide-to="0" class="active"></li>
                    <li data-target="#carouselBlackDeath" data-slide-to="1"></li>
                    <li data-target="#carouselBlackDeath" data-slide-to="2"></li>
                </ol>
                <div class="carousel-inner">
                    <div class="carousel-item active"><img src="https://cdn.britannica.com/70/226470-138-F1C63B51/what-was-Black-Death-pandemic.jpg" class="d-block w-100 carousel-img-custom" alt="Plague Doctor"></div>
                    <div class="carousel-item"><img src="https://images.unsplash.com/photo-1599488615731-7e58095c0509?auto=format&fit=crop&w=1000&q=80" class="d-block w-100 carousel-img-custom" alt="Bacteria"></div>
                    <div class="carousel-item"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/Pieter_Bruegel_the_Elder_-_The_Triumph_of_Death_-_WGA3467.jpg/1200px-Pieter_Bruegel_the_Elder_-_The_Triumph_of_Death_-_WGA3467.jpg" class="d-block w-100 carousel-img-custom" alt="Art"></div>
                </div>
                <a class="carousel-control-prev" href="#carouselBlackDeath" role="button" data-slide="prev"><span class="carousel-control-prev-icon" aria-hidden="true"></span></a>
                <a class="carousel-control-next" href="#carouselBlackDeath" role="button" data-slide="next"><span class="carousel-control-next-icon" aria-hidden="true"></span></a>
            </div>
            <p class="detailed-Explaination-card-description">
                The **Black Death** was one of the most devastating pandemics in human history, peaking in Europe between 1347 and 1351. It is believed to have been caused by the bacterium **Yersinia pestis**, which is typically transmitted to humans through the bite of **infected flea vectors** living on rodents, primarily rats.
            </p>
            <p class="detailed-Explaination-card-description">
                The most common form of the disease was **bubonic plague**, characterized by painful, swollen lymph nodes (called 'buboes') and fever. It also manifested as the more fatal pneumonic plague, which was spread directly from person to person through the air.
            </p>
            <p class="detailed-Explaination-card-description">
                The pandemic resulted in the deaths of an estimated 75 to 200 million people in Eurasia and North Africa, peaking in Europe where it wiped out **30–60% of the total population**. This catastrophic loss of life had profound effects on European social, economic, and religious structures.
            </p>

            <div class="video-link-container">
                <span class="font-weight-bold mr-2">Related Media:</span>
                <a href="https://youtu.be/m5q-PIN3KSE?si=PJoxDwnpf8OiCE0N" target="_blank" class="text-primary font-weight-bold">
                    <i class="fab fa-youtube text-danger"></i> The Black Death Explained
                </a>
            </div>

            <button class="btn btn-primary w-100 mt-3 btn-lg btn-animated" onclick="displayPage('nextpage')">← Back to Virus List</button>
        </div>
    </div>

    <div id="spanishflu-detail" class="detailed-Explaination-bg-container d-none">
        <h1 class="detailed-Explaination-heading">Detailed Explanation</h1>
        <div class="detailed-view-card-container">
            <h1 class="detailed-Explaination-card-heading mb-3">The 1918 "Spanish" Flu Pandemic</h1>
            <div id="carouselSpanishFlu" class="carousel slide" data-ride="carousel">
                <ol class="carousel-indicators">
                    <li data-target="#carouselSpanishFlu" data-slide-to="0" class="active"></li>
                    <li data-target="#carouselSpanishFlu" data-slide-to="1"></li>
                    <li data-target="#carouselSpanishFlu" data-slide-to="2"></li>
                </ol>
                <div class="carousel-inner">
                    <div class="carousel-item active"><img src="https://www.hud.ac.uk/media/assets/photo/news/2018/september/09-doyle-main.jpg" class="d-block w-100 carousel-img-custom" alt="Flu"></div>
                    <div class="carousel-item"><img src="https://upload.wikimedia.org/wikipedia/commons/e/e2/Emergency_hospital_during_Influenza_epidemic_NLR95.jpg" class="d-block w-100 carousel-img-custom" alt="Hospital"></div>
                    <div class="carousel-item"><img src="https://upload.wikimedia.org/wikipedia/commons/3/3c/Policeman_wears_a_mask_for_protection_against_influenza._-_NARA_-_533607.jpg" class="d-block w-100 carousel-img-custom" alt="Mask"></div>
                </div>
                <a class="carousel-control-prev" href="#carouselSpanishFlu" role="button" data-slide="prev"><span class="carousel-control-prev-icon" aria-hidden="true"></span></a>
                <a class="carousel-control-next" href="#carouselSpanishFlu" role="button" data-slide="next"><span class="carousel-control-next-icon" aria-hidden="true"></span></a>
            </div>
            <p class="detailed-Explaination-card-description">
                The **1918 Influenza Pandemic**, often referred to as the Spanish Flu, was an unusually deadly **influenza pandemic** caused by the **H1N1 influenza A virus**. It lasted from February 1918 to April 1920.
            </p>
            <p class="detailed-Explaination-card-description">
                This pandemic infected an estimated **500 million people**—about one-third of the world's population at the time—in four successive waves. The death toll is estimated to have been between **50 million and 100 million** worldwide, making it one of the deadliest epidemics in human history.
            </p>
            <p class="detailed-Explaination-card-description">
                A unique feature of the 1918 flu was that it primarily killed healthy young adults, a demographic usually resistant to influenza. It is thought that the severity was due to the virus provoking a "cytokine storm" in the robust immune systems of younger people, leading to severe lung damage.
            </p>

            <div class="video-link-container">
                <span class="font-weight-bold mr-2">Related Media:</span>
                <a href="https://youtu.be/XQ9WX4qVxEo?si=BzdJpOMhggVH9TH_" target="_blank" class="text-primary font-weight-bold">
                    <i class="fab fa-youtube text-danger"></i> 1918 Spanish Flu Documentary
                </a>
            </div>

            <button class="btn btn-primary w-100 mt-3 btn-lg btn-animated" onclick="displayPage('nextpage')">← Back to Virus List</button>
        </div>
    </div>

    <div id="smallpox-detail" class="detailed-Explaination-bg-container d-none">
        <h1 class="detailed-Explaination-heading">Detailed Explanation</h1>
        <div class="detailed-view-card-container">
            <h1 class="detailed-Explaination-card-heading mb-3">Smallpox (Variola Virus)</h1>
            <div id="carouselSmallpox" class="carousel slide" data-ride="carousel">
                <ol class="carousel-indicators">
                    <li data-target="#carouselSmallpox" data-slide-to="0" class="active"></li>
                    <li data-target="#carouselSmallpox" data-slide-to="1"></li>
                    <li data-target="#carouselSmallpox" data-slide-to="2"></li>
                </ol>
                <div class="carousel-inner">
                    <div class="carousel-item active"><img src="https://ssl.adam.com/graphics/images/en/19059.jpg" class="d-block w-100 carousel-img-custom" alt="Smallpox"></div>
                    <div class="carousel-item"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/92/Edward_Jenner._Oil_painting_by_J._Northcote._Wellcome_V0023503.jpg/800px-Edward_Jenner._Oil_painting_by_J._Northcote._Wellcome_V0023503.jpg" class="d-block w-100 carousel-img-custom" alt="Jenner"></div>
                    <div class="carousel-item"><img src="https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=1000&q=80" class="d-block w-100 carousel-img-custom" alt="Lab"></div>
                </div>
                <a class="carousel-control-prev" href="#carouselSmallpox" role="button" data-slide="prev"><span class="carousel-control-prev-icon" aria-hidden="true"></span></a>
                <a class="carousel-control-next" href="#carouselSmallpox" role="button" data-slide="next"><span class="carousel-control-next-icon" aria-hidden="true"></span></a>
            </div>
            <p class="detailed-Explaination-card-description">
                **Smallpox** was an infectious disease caused by the **Variola virus**. It is estimated to have killed up to **300 million people** in the 20th century alone. The disease was characterized by a distinctive, severe rash and highly infectious sores, often resulting in blindness or permanent scarring for survivors.
            </p>
            <p class="detailed-Explaination-card-description">
                Smallpox is historically significant because it is the **only human infectious disease to have been completely eradicated** worldwide. This was achieved through an aggressive global vaccination campaign led by the World Health Organization (WHO), culminating in the last naturally occurring case being diagnosed in 1977 in Somalia.
            </p>
            <p class="detailed-Explaination-card-description">
                The vaccine for smallpox, developed by **Edward Jenner** in 1796, was the first successful vaccine ever developed, marking a critical turning point in medical history.
            </p>

            <div class="video-link-container">
                <span class="font-weight-bold mr-2">Related Media:</span>
                <a href="https://youtu.be/dVmkYSkQEN8?si=U7jvbpfcIP4xBEis" target="_blank" class="text-primary font-weight-bold">
                    <i class="fab fa-youtube text-danger"></i> Smallpox: The Invisible Killer
                </a>
            </div>

            <button class="btn btn-primary w-100 mt-3 btn-lg btn-animated" onclick="displayPage('nextpage')">← Back to Virus List</button>
        </div>
    </div>

    <div id="covid19-detail" class="detailed-Explaination-bg-container d-none">
        <h1 class="detailed-Explaination-heading">Detailed Explanation</h1>
        <div class="detailed-view-card-container">
            <h1 class="detailed-Explaination-card-heading mb-3">COVID-19 (Coronavirus Disease 2019)</h1>
            <div id="carouselCovid" class="carousel slide" data-ride="carousel">
                <ol class="carousel-indicators">
                    <li data-target="#carouselCovid" data-slide-to="0" class="active"></li>
                    <li data-target="#carouselCovid" data-slide-to="1"></li>
                    <li data-target="#carouselCovid" data-slide-to="2"></li>
                </ol>
                <div class="carousel-inner">
                    <div class="carousel-item active"><img src="https://ichef.bbci.co.uk/live-experience/cps/1024/cpsprodpb/3FEC/production/_111446361_cvni.jpg" class="d-block w-100 carousel-img-custom" alt="Covid"></div>
                    <div class="carousel-item"><img src="https://images.unsplash.com/photo-1584634731339-252c581abfc5?auto=format&fit=crop&w=1000&q=80" class="d-block w-100 carousel-img-custom" alt="Mask"></div>
                    <div class="carousel-item"><img src="https://images.unsplash.com/photo-1584036561566-b4521f62b51e?auto=format&fit=crop&w=1000&q=80" class="d-block w-100 carousel-img-custom" alt="Vaccine"></div>
                </div>
                <a class="carousel-control-prev" href="#carouselCovid" role="button" data-slide="prev"><span class="carousel-control-prev-icon" aria-hidden="true"></span></a>
                <a class="carousel-control-next" href="#carouselCovid" role="button" data-slide="next"><span class="carousel-control-next-icon" aria-hidden="true"></span></a>
            </div>
            <p class="detailed-Explaination-card-description">
                **COVID-19** is an infectious disease caused by the **SARS-CoV-2 virus**, a novel coronavirus. It was first identified in Wuhan, China, in late 2019, leading to a global pandemic that began in 2020. The disease primarily affects the respiratory system, with symptoms ranging from mild cold-like symptoms to severe pneumonia and multi-organ failure.
            </p>
            <p class="detailed-Explaination-card-description">
                Transmission occurs mainly through respiratory droplets when an infected person coughs, sneezes, sings, talks, or breathes. Its high rate of transmission and the fact that it can cause serious illness, even in young people, made it a severe public health crisis.
            </p>
            <p class="detailed-Explaination-card-description">
                The global response included unprecedented non-pharmaceutical interventions (lockdowns, mask mandates, social distancing) and the rapid development of **mRNA and viral vector vaccines**, which significantly changed the course of the pandemic by reducing severe illness and death.
            </p>

            <div class="video-link-container">
                <span class="font-weight-bold mr-2">Related Media:</span>
                <a href="https://youtu.be/I-Yd-_XIWJg?si=6CzCAf1koDsjK2WT" target="_blank" class="text-primary font-weight-bold">
                    <i class="fab fa-youtube text-danger"></i> What is Coronavirus?
                </a>
            </div>

            <button class="btn btn-primary w-100 mt-3 btn-lg btn-animated" onclick="displayPage('nextpage')">← Back to Virus List</button>
        </div>
    </div>

</body>

</html>
