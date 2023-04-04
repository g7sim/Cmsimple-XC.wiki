== CSS-Prefixer and Minifier ==

_Cmsimple XC_ has "css-crush":https://github.com/g7sim/cmsimple-XH-CL/tree/master/assets/crush under /assets, which has autoprefixer, minifier, output_dir-variable (among others) to specify an output directory for compiled files and more. 

You can run it with Javascript and also with Php, where You must include a settings.php in the template (have a look at "Echoplex-Start":https://the-echoplex.net/csscrush/#getting-started--php) or insert crush-php-code directly in the template before : < /head>
...

< ?php include 'settings.php'; ?>  or better if(file_exists('settings.php')) include 'settings.php';
in which You can load crush and the css'es - like

< ?php
const csscrush = require('csscrush');

* function crushp(){
$crushreq = './assets/crush/CssCrush.php'; 
if (($crushreq) == TRUE) { require_once  $crushreq; }

** _css files to handle - this official syntax is disturbing and evtl. needs pathes! See beyond !_**

csscrush_tag('css/styles.css');

csscrush.watch('./css/styles.css');
....}

crushp();

$crushvar = csscrush_tag($crushcss); // Compiles the CSS file and contains the following link tag:
< link rel="stylesheet" href="css/styles.crush.css" media="all" / >
....

***

** **Since** Cmsimple XH 8.2 css-crush is now automatic called in the userfunctions.php.
You can now call it in a parallel settings.php or in the template with :

.....
< ?php echo head();
$file1 = __DIR__ . '/stylecrush.css';
echo csscrush_tag($file1);
 ?>
</head>

and rename the stylesheet.css to stylecrush.css. Then make an empty new stylesheet.css for already prefixed and minimized css-files.

You should not applicate crush at bootstrap3(.min).css or bootstrap4(.min).css, which are already minified and autoprefixed (or to seldom css-files with very deep nested structures.) 
Files referenced with the @import directive are inlined directly to save on http requests. 
// Compile and watch file. Returns event emitter (triggers 'data' on compile) : csscrush.watch('./styles.css');

* You can also add css - files with Php like:
Var1 = file_get_contents(./..../file1.css);
var1 .= file_get_contents(./..../filee.css);
Var1 .= file_get_contents(./..../file3.css); 