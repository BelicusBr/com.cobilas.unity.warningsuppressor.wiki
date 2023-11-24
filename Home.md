<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Warning Suppressor</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.0.0/dist/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
        <link rel="stylesheet" href="assets/css/font_awesome-4.7.0.css">
        <link rel="stylesheet" href="assets/css/main.css">
    </head>
    <body>
        <div class="container-fluid">
            <nav class="row bg-dark text-white">
                <div class="col text-left">
                    <h2>Warning Suppressor</h2>
                </div>
                <div class="col text-right align-self-center">
                    <a href="Index.html"><img src="assets/images/portugal.png" alt="Portuguese" title="Portuguese"></a>
                    <a href="Index-en.html"><img src="assets/images/great britain.png" alt="English" title="English"></a>
                </div>
            </nav>
            <section class="container mt-2 text-dark">
                <div class="card bg-warning mb-2">
                    <h3 class="card-header"><i class="fa fa-exclamation-triangle"></i> Attention</h3>
                    <div class="card-body">
                        <p>The development of this package is done during my free time.
                            If you find a bug and that ritual opens an issues, depending
                            free time that I have, I'll act like justice is slow but it doesn't fail.
                            And if you have a feedback and just open an issues too.
                        </p>
                    </div>
                </div>
                <h3>Installation</h3>
                <ul>
                    <li><h5>npm</h5>
                        <img src="assets/images/install_npm_NoWarng.png" alt="install_npm_NoWarng.png">
                    </li>
                    <li><h5>git url</h5>
                        <img src="assets/images/install_github_NoWarng.png" alt="install_github_NoWarng.png">
                    </li>
                </ul>
                <hr>
                <h2>Use mode</h2>
                <div class="container">
                    <h4>Global no warning</h4>
                    <div class="media">
                        <img class="align-self-start mr-2" src="assets/images/UseGlobalNoWar.png">
                        <div class="media-body">
                            <p>Global warning suppressor is used to generate warning suppression for all assemblies.</p>
                        </div>
                    </div>
                    <div class="media mt-3">
                        <img class="align-self-start mr-2" src="assets/images/UseGlobalNoWar2.png">
                        <div class="media-body">
                            <p>Enter CheckID in the field below 'No War' and end with <kbd>;</kbd>.</p>
                        </div>
                    </div>
                    <div class="card bg-dark text-white mt-3 h-25">
                        <p class="h5 ml-3">Exemple: <code>IDE0017;IDE0018;IDE0019;</code></p>
                    </div>
                    <h4 class="mt-2">Individual no warning</h4>
                    <div class="media mt-3">
                        <img class="align-self-start mr-2" src="assets/images/IndividualNoWar.png">
                        <div class="media-body">
                            <p>Local warning suppressor creates specific deletions for each assembly.</p>
                        </div>
                    </div>
                    <h5>Applay no warning</h5>
                    <p>This option ensures that local suppression is applied at the expense of global suppression.</p>
                    <h5>Applay global no warning</h5>
                    <p>This option applies global suppression if local suppression is not checked.</p>
                    <h5>No War</h5>
                    <p>Enter CheckID in the field below 'No War' and end with <kbd>;</kbd>.</p>
                    <div class="card bg-dark text-white mt-3">
                        <h6 class="card-header">Exemple</h6>
                        <pre class="card-body pre-scrollable text-white">
                            <code>
    IDE0017;IDE0018;IDE0019;
    exp[For object members]:
    //~F:Para campo
    //~P:Para propriedade(Including indexers)
    //~T:Para tipo(As class, delegate, enum, interface, and struct)
    //~M:Para método(Including constructors, deconstructors, and operators)
    //~E:Para evento
    IDE0051>~M:NameSpaceTest.ClasseTest.MethodTest;IDE0051>~M:NameSpaceTest.ClasseTest.MethodTest(System.Int32);
                            </code>
                        </pre>
                    </div>
                </div>
            </section>
            <footer class="row text-center text-white bg-dark p-2 mt-3">
                <div class="col text-left">
                    <a class="h3 a-style" href="https://github.com/BelicusBr/com.cobilas.unity.warningsuppressor" target="_blank">
                        <i class="fa fa-github-square"></i> Github
                    </a>
                    <a class="h3 a-style" href="https://www.paypal.com/donate/?business=VN4RAWDSA2PBA&no_recurring=0&currency_code=BRL" target="_blank">
                        <i class="fa fa-cc-paypal"></i> Donation
                    </a>
                </div>
                <div class="col text-right align-self-center">
                    <p>BélicusBr</p>
                </div>
            </footer>
        </div>

<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/popper.js@1.12.9/dist/umd/popper.min.js" integrity="sha384-ApNbgh9B+Y1QKtv3Rn7W3mgPxhU9K/ScQsAP7hUibX39j7fakFPskvXusvfa0b4Q" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.0.0/dist/js/bootstrap.min.js" integrity="sha384-JZR6Spejh4U02d8jOt6vLEHfe/JQGiRRSQQxSfFWpi1MquVdAyjUar5+76PVCmYl" crossorigin="anonymous"></script>
    </body>
</html>