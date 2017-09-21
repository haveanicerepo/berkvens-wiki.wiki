```
// Requirements
var fs = require('fs');
var path = require('path');
var merge = require('merge-stream');
var gulp = require('gulp');
var cached = require('gulp-cached');
var remember = require('gulp-remember');
var sass = require('gulp-sass');
var scsslint = require('gulp-sass-lint');
var gutil = require('gulp-util');
var plumber = require('gulp-plumber');
var notify = require('gulp-notify');
var postcss = require('gulp-postcss');
var autoprefixer = require('autoprefixer');
var uglify = require("gulp-uglify");
var concat = require("gulp-concat");
var sourcemaps = require("gulp-sourcemaps");
var cleanCSS = require("gulp-clean-css");
var order = require("gulp-order");
var image = require('gulp-image');
var newer = require("gulp-newer");
var babel = require("gulp-babel");
var eslint = require('gulp-eslint');
var svgSymbols = require('gulp-svg-symbols');
var browserSync = require('browser-sync');
var reload = browserSync.reload;

// Input
var source_html = 'Views/**/*.cshtml';
var source_js = 'Frontend/js/**/*.js';
//var vendor_js = 'Frontend/js/vendor/*.js';
var user_js = 'Frontend/js/*.js';
var area_user_js = 'Areas/**/Frontend/js/*.js';

var source_scss = 'Frontend/scss/**/*.scss';
var images = 'images/**/*.{jpeg,jpg,png,gif,svg}';

var AreaContractorScss = 'Areas/Contractor/Frontend/scss/**/*.scss';
var AreaClientScss = 'Areas/Client/Frontend/scss/**/*.scss';

// Output
var dest_js = 'Assets/js/';
var dest_sass = 'Assets/css/';
var dest_images = 'Assets/images/';

// browserSync
gulp.task('html', function() {
    gulp.src(source_html)
        .pipe(reload({stream: true}))
});

function CompileScripts(path, dest, name) {
    var js = gulp.src(path + 'Frontend/js/**/*.js')
        .pipe(plumber())
        .pipe(sourcemaps.init())
        .pipe(babel({
            presets: ["env"]
        }))
        .pipe(uglify())
        .pipe(concat(name + '.min.js'))
        .pipe(sourcemaps.write('/maps', { includeContent: false, sourceRoot: '/Frontend/js' }))
        .pipe(gulp.dest(dest, 'Assets/js')) // Save main.min.js
        .pipe(reload({ stream: true }));

    return js;
}

// Lint js files
function javascriptTask(path, dest, name) {

    console.log(path, dest, name);

    var reportErrors = function(details) {
        var messages        = details.eslint.messages;
        var messagesLength  = details.eslint.messages.length;
        var errorMessages   = '';

        // stop if there are no messages
        if ( messagesLength === 0 ) return;

        // loop through array of messages
        for ( var error of messages ) {
          errorMessages += error.message + ' ';
        }

        // send message to user
        return notify.onError({
            title:    'JavaScript error',
            message:  'Location: ' + details.relative + ' ' + errorMessages,
            sound:    true
          })(details);
    };

    return gulp.src(path)
        .pipe(eslint({
            rules: {
                'no-use-before-define': ["error", { "functions": false, "classes": true }],
                'no-undef': 0
            },
            globals: [
                'jQuery',
                '$'
            ],
            envs: [
                'browser'
            ],
            fix: true,
            configFile: 'Frontend/linter/.eslintrc',
            useEslintrc: true
        }))
        .pipe(plumber())
        .pipe(notify(reportErrors))
        .pipe(eslint.format())
        .pipe(eslint.results(function(results) {
            // Called once for all ESLint results.
            console.log('');
            console.log('Total Results:' + results.length);
            console.log('Total Warnings:' + results.warningCount);
            console.log('Total Errors:' + results.errorCount);
            console.log('');

            if (results.errorCount === 0) {

                CompileScripts(path, dest, name);
                //gulp.start('scripts');
            }
        }))
}

// Compile scss files
gulp.task('scss', function() {   

    var generalSCSS = gulp.src(['Frontend/scss/main.scss'])
        .pipe(sourcemaps.init())
        .pipe(sass()).on('error', gutil.log)
        .pipe(postcss([autoprefixer()]))
        .pipe(concat('main.min.css'))
        .pipe(cleanCSS({compatibility: 'ie8'}))
        .pipe(sourcemaps.write('/maps', { includeContent: false, sourceRoot: '/Frontend/scss/_generated' }))
        .pipe(gulp.dest(dest_sass))
        .pipe(reload({stream: true}));

    return generalSCSS;
});

// Lint scss files
gulp.task('scss-lint', function() {
    var stream = gulp.src(source_scss)
        .pipe(scsslint({
            configFile: 'Frontend/linter/.scss-lint.yml',
            files: {
                ignore: 'Frontend/scss/bootstrap/**/*.scss'
            }
        }))
        .pipe(scsslint.format());
    stream.on('finish', function() {
        gulp.start('scss');
    });
    return stream;
})

// Optimize images
gulp.task('media', function(){
    gulp.src(images)
        .pipe(newer(dest_images))
        .pipe(image({
            pngquant: true,
            optipng: false,
            zopflipng: true,
            jpegRecompress: false,
            jpegoptim: true,
            mozjpeg: true,
            gifsicle: true,
            svgo: false //disabled svgo for now, outputs an error. use https://jakearchibald.github.io/svgomg/ for manually optimizing svgs
        }))
        .pipe(gulp.dest(dest_images));
});

// Start watching file changes
gulp.task('watch', function() {
    browserSync.init({
        host: '10.0.5.60',
        proxy: {
            target: "http://www.berkvens-mijndeur.local/contractor" // Add local URL Here
        },
        notify: false
    });

    gulp.watch(source_html, ['html']).on('change', browserSync.reload);
    gulp.watch([source_js, area_user_js], function (event) {
        var sFullPath = event.path;
        var destPath = '';
        var fileName = 'main';


        if (sFullPath.indexOf('Areas')) {
            sFullPath = sFullPath.split('Frontend')[0];
            destPath = sFullPath + 'Assets\\js\\';
            fileName = sFullPath.split('Areas\\')[1].replace('\\','');

            console.log(fileName);
        }
        else {
            sFullPath = user_js;
            destPath = dest_js;
        }

        javascriptTask(sFullPath, destPath, fileName);
    });

    //gulp.watch(vendor_js, ['js-plugins']).on('change', browserSync.reload);
    gulp.watch(source_scss, ['scss-general']).on('error', gutil.log).on('change', browserSync.reload);
    gulp.watch(area_scss, ['scss-area']).on('error', gutil.log).on('change', browserSync.reload);


});

// Default Task
gulp.task('default', ['html', 'scss-lint', 'watch']);

// SVG Sprite
gulp.task('sprites', function () {
    return gulp.src('svg/*.svg')
        .pipe(svgSymbols())
        .pipe(gulp.dest('assets'));
});

```

POGING TWEE
```
// Requirements
var fs = require('fs');
var path = require('path');
var merge = require('merge-stream');
var gulp = require('gulp');
var cached = require('gulp-cached');
var remember = require('gulp-remember');
var sass = require('gulp-sass');
var scsslint = require('gulp-sass-lint');
var gutil = require('gulp-util');
var plumber = require('gulp-plumber');
var notify = require('gulp-notify');
var postcss = require('gulp-postcss');
var autoprefixer = require('autoprefixer');
var uglify = require("gulp-uglify");
var concat = require("gulp-concat");
var sourcemaps = require("gulp-sourcemaps");
var cleanCSS = require("gulp-clean-css");
var order = require("gulp-order");
var image = require('gulp-image');
var newer = require("gulp-newer");
var babel = require("gulp-babel");
var eslint = require('gulp-eslint');
var svgSymbols = require('gulp-svg-symbols');
var browserSync = require('browser-sync');
var reload = browserSync.reload;

// Input
var source_html = 'Views/**/*.cshtml';
var source_js = 'Frontend/js/**/*.js';
//var vendor_js = 'Frontend/js/vendor/*.js';
var user_js = 'Frontend/js/*.js';
var area_user_js = 'Areas/**/Frontend/js/*.js';

var source_scss = 'Frontend/scss/**/*.scss';
var images = 'images/**/*.{jpeg,jpg,png,gif,svg}';

var AreaContractorScss = 'Areas/Contractor/Frontend/scss/**/*.scss';
var AreaClientScss = 'Areas/Client/Frontend/scss/**/*.scss';

// Output
var dest_js = 'Assets/js/';
var dest_sass = 'Assets/css/';
var dest_images = 'Assets/images/';

// browserSync
gulp.task('html', function() {
    gulp.src(source_html)
        .pipe(reload({stream: true}))
});

//var CompileScripts = gulp.task('scssCompile', function (path, dest, name) {
//    return gulp.src(path)
//        .pipe(plumber())
//        .pipe(sourcemaps.init())
//        .pipe(babel({
//            presets: ["env"]
//        }))
//        .pipe(uglify())
//        .pipe(concat(name))
//        .pipe(sourcemaps.write('/maps', { includeContent: false, sourceRoot: '/Frontend/js' }))
//        .pipe(gulp.dest(dest))
//        .pipe(reload({ stream: true }));
//})

function CompileScripts(path, dest, name) {
    console.log(path, dest, name);

    return gulp.src(path.toString())
        .pipe(plumber())
        .pipe(sourcemaps.init())
        .pipe(babel({
            presets: ["env"]
        }))
        .pipe(uglify())
        .pipe(concat(name))
        .pipe(sourcemaps.write('/maps', { includeContent: false, sourceRoot: '/Frontend/js' }))
        .pipe(gulp.dest(dest))
        .pipe(reload({ stream: true }));
}

// Lint js files
function javascriptTask(path, dest, name) {
    var reportErrors = function(details) {
        var messages        = details.eslint.messages;
        var messagesLength  = details.eslint.messages.length;
        var errorMessages   = '';

        // stop if there are no messages
        if ( messagesLength === 0 ) return;

        // loop through array of messages
        for ( var error of messages ) {
            errorMessages += error.message + ' ';
        }

        // send message to user
        return notify.onError({
            title:    'JavaScript error',
            message:  'Location: ' + details.relative + ' ' + errorMessages,
            sound:    true
        })(details);
    };

    return gulp.src(path)
        .pipe(eslint({
            rules: {
                'no-use-before-define': ["error", { "functions": false, "classes": true }],
                'no-undef': 0
            },
            globals: [
                'jQuery',
                '$'
            ],
            envs: [
                'browser'
            ],
            fix: true,
            configFile: 'Frontend/linter/.eslintrc',
            useEslintrc: true
        }))
        .pipe(plumber())
        .pipe(notify(reportErrors))
        .pipe(eslint.format())
        .pipe(eslint.results(function(results) {
            // Called once for all ESLint results.
            console.log('');
            console.log('Total Results:' + results.length);
            console.log('Total Warnings:' + results.warningCount);
            console.log('Total Errors:' + results.errorCount);
            console.log('');

            if (results.errorCount === 0) {
                CompileScripts(path, dest, name);
            }
        }))
}

// Compile scss files
gulp.task('scss', function() {   
    var generalSCSS = gulp.src(['Frontend/scss/main.scss'])
        .pipe(sourcemaps.init())
        .pipe(sass()).on('error', gutil.log)
        .pipe(postcss([autoprefixer()]))
        .pipe(concat('main.min.css'))
        .pipe(cleanCSS({compatibility: 'ie8'}))
        .pipe(sourcemaps.write('/maps', { includeContent: false, sourceRoot: '/Frontend/scss/_generated' }))
        .pipe(gulp.dest(dest_sass))
        .pipe(reload({stream: true}));

    return generalSCSS;
});

// Lint scss files
gulp.task('scss-lint', function() {
    var stream = gulp.src(source_scss)
        .pipe(scsslint({
            configFile: 'Frontend/linter/.scss-lint.yml',
            files: {
                ignore: 'Frontend/scss/bootstrap/**/*.scss'
            }
        }))
        .pipe(scsslint.format());
    stream.on('finish', function() {
        gulp.start('scss');
    });
    return stream;
})

// Optimize images
gulp.task('media', function(){
    gulp.src(images)
        .pipe(newer(dest_images))
        .pipe(image({
            pngquant: true,
            optipng: false,
            zopflipng: true,
            jpegRecompress: false,
            jpegoptim: true,
            mozjpeg: true,
            gifsicle: true,
            svgo: false //disabled svgo for now, outputs an error. use https://jakearchibald.github.io/svgomg/ for manually optimizing svgs
        }))
        .pipe(gulp.dest(dest_images));
});

// Start watching file changes
gulp.task('watch', function() {
    //browserSync.init({
    //    host: '10.0.5.60',
    //    proxy: {
    //        target: "http://www.berkvens-mijndeur.local/contractor" // Add local URL Here
    //    },
    //    notify: false
    //});

    gulp.watch(source_html, ['html']).on('change', browserSync.reload);
    gulp.watch([source_js, area_user_js], function (event) {
        var fullPath = '';
        var destPath = '';
        var fileName = '';

        if (event.path.indexOf('Contractor')) {
            fullPath = '/Areas/Contractor/Frontend/js/**/*.js';
            destPath = '/Areas/Contractor/Assets/js';
            fileName = 'contractor.min.js';
        } else if (event.path.indexOf('Customer')) {
            fullPath = '/Areas/Customer/Frontend/js/**/*.js';
            destPath = '/Areas/Customer/Assets/js';
            fileName = 'customer.min.js';
        } else {
            fullPath = '/Frontend/js/**/*.js';
            destPath = '/Assets/js';
            fileName = 'main.min.js';
        }

        javascriptTask(fullPath, destPath, fileName);
    });

    //gulp.watch(vendor_js, ['js-plugins']).on('change', browserSync.reload);
    //gulp.watch(source_scss, ['scss-general']).on('error', gutil.log).on('change', browserSync.reload);
    //gulp.watch([AreaClientScss, AreaContractorScss], ['scss-area']).on('error', gutil.log).on('change', browserSync.reload);
});

// Default Task
gulp.task('default', ['watch']);

// SVG Sprite
gulp.task('sprites', function () {
    return gulp.src('svg/*.svg')
        .pipe(svgSymbols())
        .pipe(gulp.dest('assets'));
});

```