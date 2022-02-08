As of [e899dc8b8aaeb89058e2014838d324d12e72d26a](https://github.com/wrye-bash/wrye-bash/commit/e899dc8b8aaeb89058e2014838d324d12e72d26a),
Wrye Bash is high DPI-aware. This page acts as a intro to high DPI and contains
guidelines for devs to observe so that Wrye Bash works properly on high DPI
displays.

## Intro to High DPI
A high DPI display has an increased *pixel density* compared to 'normal'
displays. That means they have more pixels per inch of physical display than
used to be the case in the past (referred to as dots (= pixels) per inch
=> DPI). The problem is that applications that are not DPI-aware will have one
of two behaviors on these displays:
 - All its GUI components will become really small
 - The entire GUI is scaled up - now the components have a normal size, but
   look really blurry

The solution is to make applications aware of being on a high DPI display so
that they can draw higher resolution versions of their components and
graphics. This brings us the best of both worlds: crisp, high-resolution GUIs
that are visually just as big as on a normal display. The downside is, of
course, that applications need edits to their code to support this.

The usual application-side change that needs to be made is to specify sizes,
distances, etc. in device-independent pixels (DIP), which the GUI library can
then scale up to the right DPI. An exception here are Apple's devices, which
automatically perform all DPI scaling OS-side. The only thing you have to do is
use a GUI framework that's aware of this and set the high DPI flag in your
plist (see the links below for more info, especially Qt's).

Some links with much more extensive information:
 - [Qt docs on high DPI](https://doc.qt.io/qt-5/highdpi.html)
 - [wxPython docs on high DPI](https://wxpython.org/Phoenix/docs/html/high_dpi_overview.html)

## High DPI in wxPython
See the wxPython link above, but in short:
 - Use [FromDIP](https://wxpython.org/Phoenix/docs/html/wx.Window.html#wx.Window.FromDIP)
   / [ToDIP](https://wxpython.org/Phoenix/docs/html/wx.Window.html#wx.Window.ToDIP)
   to convert between DIPs and physical pixels
 - Use [GetContentScaleFactor](https://wxpython.org/Phoenix/docs/html/wx.Window.html#wx.Window.GetContentScaleFactor)
   when you can't use FromDIP/ToDIP
 - The approach to icons seems to be "shrug, implement it yourself"

Also note that all of those methods were added in wxPython 4.1. Before that
version, doing high DPI with wxPython was basically impossible.

## High DPI in Wrye Bash
Wrye Bash works entirely with device-independent pixels as of the commit linked
above. The only exceptions are a couple classes that need a lot of de-wx work
anyways (e.g. `gui.Picture`). As long as you only interact with our `gui` library,
all conversions to/from device-independent pixels should be done automatically
without you even noticing. If you ever edit the gui library itself though, and
as a result interact with wx directly, keep the guidelines in the section above
in mind.

Images are a sticking point. De-wx'ing hasn't really reached our image handling
yet, but ideally we'd use SVGs for all our images instead of packaging the
different sizes as we do right now. This will allow us to support any size
displays, even crazy future ones with *really* high DPI values. For future
reference, [here's a link](https://wxpython.org/Phoenix/docs/html/wx.svg.html)
to wxPython's SVG docs. See [#557](https://github.com/wrye-bash/wrye-bash/issues/557)
for the tracking issue on this point.
