<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">


  <title>Zombie Expansion</title>
  <link rel="icon" href="images/zombie_expansion.png" type="image/x-icon">
  <link href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body {
      background: url("images/zombies.png") no-repeat center center fixed;
      background-size: cover;
      margin-bottom: 60px;
    }
    .wall {
      background-color: white;
      padding: 40px 20px 200px;
      margin-top: 20px;
      border-radius: 10px;
      position: relative;
    }
    .card {
      position: relative;
      z-index: 2;
      margin-top: -200px;
      flex: 1;
      margin: 0 10px 20px; 
    }

    .box-container {
        top: 50%; 
        right: 20px; 
        transform: translateY(-50%); 
        z-index: 999; 
        margin-bottom: 30px;
        margin-top: -100px;
        position: relative;
        justify-content: center;
        align-items: center;
        z-index: 1;
    }
    .portable-infobox {
        border: 1px solid #ccc;
        background-color: #f9f9f9;
        padding: 10px;
    }
    .heading-container {
      text-align: center;
      margin-bottom: 30px; 
    }
    .flex-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .back-to-top {
        position: fixed;
        bottom: 70px;
        right: 20px;
        display: none;
        background-color: #007bff;
        color: #fff;
        border: none;
        border-radius: 5px;
        padding: 10px 20px;
        cursor: pointer;
        transition: background-color 0.3s;
        z-index: 999;
    }
    .back-to-top:hover {
      background-color: #0056b3;
    }
    footer {
    position: fixed;
    left: 0;
    bottom: 0;
    width: 100%;
    background-color: #f8f9fa;
    text-align: center;
    padding: 5px 0;
    z-index: 3;
   }
   
   @media (max-width: 768px) {
    .card {
      width: 100%;
    }
  }
.card-row {
  display: flex;
  flex-wrap: wrap;
}
   
  </style>
</head>
<body>
    <nav class="navbar navbar-expand-sm navbar-dark bg-dark fixed-top">
        <div class="container-fluid">
          <a class="navbar-brand" href="#"><img src="images/XxCreeperxXlogo.png" height="30px" width="30px" alt="XxCreeperxX"></a>
          <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mynavbar">
            <span class="navbar-toggler-icon"></span>
          </button>
          <div class="collapse navbar-collapse" id="mynavbar">
            <ul class="navbar-nav me-auto">
              <li class="nav-item">
                <a class="nav-link disabled" href="#">Main Page</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" href="zombie-wiki.html">Zombie Expansion Wiki</a>
              </li>
            </ul>
          </div>
        </div>
      </nav>

<div class="container">
  <div class="row">
    <div class="col-lg-12">
      <div class="wall">
        <div class="heading-container">
        <h1>Zombies</h1>
      </div>
      <div class="container>">
       <h3>The Zombies</h3>
       <p>This is the page where you can find all the zombies</p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p></p>
       <p><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br></p>
      
        <div class="flex-container">
            <div></div>
                <div class="box-container">
                    <aside role="region" class="portable-infobox pi-background pi-border-color pi-theme-wikia pi-layout-default" style="display: inline-block; position: relative; vertical-align: bottom; overflow: hidden;">
                        <h2 class="pi-item pi-item-spacing pi-title pi-secondary-background" data-source="title">The Zombies</h2>
                        <figure class="pi-item pi-image" data-source="image">
                            <a href="#" class="image image-thumbnail" title="The Original Zombie Boss" style="display: inline-block; position: relative; vertical-align: bottom; overflow: hidden;">
                                <img src="images/zombiebossnew.png" class="pi-image-thumbnail" data-relevant="1" alt="" width="400" height="400" data-image-key="zombiebossnew.png" data-image-name="zombiebossnew.png" style="transform: scale(1); transition: transform 0.3s ease-in-out 0s;">
                                <div style="position: absolute; bottom: 0px; right: 0px; width: 100%; height: 100%;">
                                    <div class="gallery-icon-container view-image">
                                        <div class="icon-container view-image" aria-label="view image">
                                            <svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 18 18" width="1em" height="1em">
                                                <defs>
                                                    <path id="IconImagesSmall__a" d="M11 15h-.586L3 7.586V7h8v8zm-8 0v-4.586L7.586 15H3zm9-10a1 1 0 011 1v10a1 1 0 01-1 1H2a1 1 0 01-1-1V6a1 1 0 011-1h10zm4-4a1 1 0 011 1v10a1 1 0 11-2 0V3H6a1 1 0 110-2h10z"></path>
                                                </defs>
                                                <use xlink:href="#IconImagesSmall__a" fill-rule="evenodd"></use>
                                            </svg>
                                        </div>
                                    </div>
                                </div>
                            </a>
                            <figcaption class="pi-item-spacing pi-caption"><span class="color-gray">The Zombie Boss (originally the main zombie of the mod)</span>  </figcaption>
                        </figure>
                    </aside>
                </div>
            </div>  
        </div>
        <div class="row card-row">
          <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="bowzombie.html" class="card-link">
              <div class="card">
                <img src="images/bowzombie.png" class="card-img-top" alt="Bow Zombie">
                <div class="card-body">
                  <h5 class="card-title">Bow Zombie</h5>
                </div>
              </div>
            </a>
          </div>
          <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="crimsonzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Crimson Zombie">
                <div class="card-body">
                  <h5 class="card-title">Crimson Zombie</h5>
                  

                </div>
              </div>
            </a>
          </div>
          <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="fleshhoardere.html" class="card-link">
              <div class="card">
                <img src="images/bowzombie.png" class="card-img-top" alt="Flesh Hoarder">
                <div class="card-body">
                  <h5 class="card-title">Flesh Hoarder</h5>
                </div>
              </div>
            </a>
          </div>
          <br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br> <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="frozenzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Frozen Zombie">
                <div class="card-body">
                  <h5 class="card-title">Frozen Zombie</h5>

                </div>
              </div>
            </a>
          </div>
          <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="sculkzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Sculk Zombie">
                <div class="card-body">
                  <h5 class="card-title">Sculk Zombie</h5>
          
                </div>
            </div>
          </a>
        </div>
        <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="soulzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Soul Zombie">
                <div class="card-body">
                  <h5 class="card-title">Soul Zombie</h5>
          
                </div>
            </div>
          </a>
        </div>
        <br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><div class="col-lg-4 col-md-6 col-sm-12">
            <a href="strongbowzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Strong Bow Zombie">
                <div class="card-body">
                  <h5 class="card-title">Strong Bow Zombie</h5>
          
                </div>
            </div>
          </a>
        </div>
        <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="soulzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Soul Zombie">
                <div class="card-body">
                  <h5 class="card-title">Soul Zombie</h5>
          
                </div>
            </div>
          </a>
        </div>
        <div class="col-lg-4 col-md-6 col-sm-12">
            <a href="strongbowzombie.html" class="card-link">
              <div class="card">
                <img src="images/items.png" class="card-img-top" alt="Strong Bow Zombie">
                <div class="card-body">
                  <h5 class="card-title">Strong Bow Zombie</h5>
          
                </div>
            </div>
          </a>
        </div>
        <br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><div class="col-lg-4 col-md-6 col-sm-12">
            <a href="zombieboss.html" class="card-link">
              <div class="card">
                <img src="images/zombiebossnew.png" class="card-img-top" alt="Zombie Boss">
                <div class="card-body">
                  <h5 class="card-title">Zombie Boss</h5>
          
                </div>
            </div>
          </a>
        </div>
        
          
          <footer>
            <p>&copy; 2024 <b>XxCreeperxX</b> All rights reserved.</p>
          </footer>
          <button onclick="topFunction()" class="back-to-top" id="back-to-top" title="Go to top">Back to Top</button>
          
        </div>
      </div>
    </div>
  </div>
</div>


<script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.5.4/dist/umd/popper.min.js"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>

<script>
    window.onscroll = function() {scrollFunction()};
    
    function scrollFunction() {
      if (document.body.scrollTop > 20 || document.documentElement.scrollTop > 20) {
        document.getElementById("back-to-top").style.display = "block";
      } else {
        document.getElementById("back-to-top").style.display = "none";
      }
    }
    
    function topFunction() {
      document.body.scrollTop = 0; 
      document.documentElement.scrollTop = 0; 
    }
    </script>
</body>
</html>
