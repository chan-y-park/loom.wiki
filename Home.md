# loom to do list

## urgent

## README
* update the screenshot

## framework

* modify get_json_data(), set_json_data() to use the same attributes list as get_data_size().
* set a branch cut as an angled ray and find intersections with branch cuts using CGAL.
* mark and skip the phase if it fails to get a spectral network at that phase.
* adjust mass limit automatically
* adjust step near a puncture
* Mathematica JSON plotter?
* remove process pool
* automatically find punctures and analyze them
* decorate warning messages.
* remove grandchildren processes and maintain a cpu queue?

## web framework
* Bokeh tools not working on Chrome.
  * http://stackoverflow.com/questions/31618177/unable-to-select-bokeh-tools
* grace fallback web page when an error occurs.
* large file transfer fails.
  * ''[Mon Nov 16 15:23:43 2015] [error] [client 128.6.24.217] Timeout when reading response headers from daemon process 'loom': /var/www/loom/webmain.wsgi, referer: http://het-math2.physics.rutgers.edu/loom/plot''
* figure our how apache2 manages WSGI threads
  * https://code.google.com/p/modwsgi/wiki/RegisteringCleanupCode
  * https://docs.python.org/2/library/atexit.html
* record the running time, the amount of data, and the uuid in a file
* change icon in the title bar of a web browser

## web UI 

### index page
* include ADE paper
* include a list of collaborators
  * use SymPy's script
    * https://github.com/sympy/sympy/blob/master/bin/authors_update.py
    * They use the date order, but the script use the topo order and then reshuffles it by hand to keep it into the date order.
  * ``git log --date-order --reverse --format="%aN" | awk ' !x[$0]++'``
* explain how the differentials should be formatted.

### config page
* make a check page
  * goes over only one iteration and draw primary S-walls only.
* check the given differentials are right ones.

### progress page
* add a progress bar, which will be useful when generating multiple networks.
* print the plot size in bytes or make a progress page when drawing/loading a plot

### plot page
* add a button to put all the infos on the plot.
* make more mobile-friendly.
  * add prev/next buttons in addition to the slider, which doesn't work well on a mobile device.
* currently rational root components are displayed in floats; change it to strings.
* display weight pairs, too, for intersection pairing.
* calculate the phase and display it.
* prevent vertical zoom-in with wheel.
* add title to the plot using description
* change slider title
* Bokeh tools
  * reset tool callback
  * add a reading cursor tool for the bokeh plot
* generate button in the plot page not working
* redraw branch cut after resizing
* make data load page
* add no color option to the plot
* apply plot_range to bokeh plot