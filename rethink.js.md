    var r           = require('rethinkdb');

    var chalk       = require("chalk"),
        fs          = require("graceful-fs"),
        path        = require("path"),
        q           = require("q"),
        util        = require("gulp-util"),
        yargs       = require('yargs'),

        writeEntity = require("./lib/fs").writeEntity,

        meta        = require('./app/meta');

    var readdir = function(dir) {
      var deferred = q.defer();
      fs.readdir(dir, function (err, data) {
        if (err) {deferred.reject(err)}
        else { deferred.resolve(data) }
      });
      return deferred.promise;
    };

    function readFile(dir) {
      return function(filename) {
        var deferred = q.defer();
        fs.readFile(path.join(dir,filename), 'utf-8', function (err, data) {
          if (err) {deferred.reject(err)}
          else { deferred.resolve(data) }
        });
        return deferred.promise;
      };
    };

    function processDirectory(a) {
      var directory = a[0], table = a[1];

      var source_directory = path.join(meta.rawRoot,directory);

      readdir(source_directory)
      .then(function (filenames) {
        util.log(chalk.blue(directory),"Read "+filenames.length+" files.");
        var promises = filenames.map(readFile(source_directory));
        return q.all(promises);
      })
      .then(function(entityFileTexts) {
        entityFileTexts.forEach(function(json) {

          var entity = {};
          try {
            entity = JSON.parse(json);

            r.db("songcharts").table(table)
            .insert(entity).run(connection, function(err, result) {
                if (err) throw err;
                console.log(JSON.stringify(result, null, 2));
            })

          } catch(err) {
            util.log(chalk.blue(directory),chalk.red(err.message),json);
          }

        });

      })
      .catch(function (error) {
        util.log("ERROR:",error);
      })

    }

    var connection = null;

    r.connect( {host: 'localhost', port: 28015}, function(err, conn) {
        if (err) throw err;
        connection = conn;

        [
          ["song","songs"],
          ["artist","artists"],
          ["genre","genres"],
          ["geo","locations"],
          ["source","sources"],
          ["playlist","playlists"],
          ["tag","tags"]
        ].forEach(processDirectory);

    })
