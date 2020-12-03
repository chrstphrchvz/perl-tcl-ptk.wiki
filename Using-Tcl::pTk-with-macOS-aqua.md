(This is currently a draft and might be incorporated into the [POD for Tcl::pTk](https://metacpan.org/pod/Tcl::pTk).)

One reason for using Tcl::pTk is to use the native Aqua UI on macOS. (Currently, Perl/Tk only supports X11 on macOS; it is unknown if it will ever support Aqua. See https://github.com/eserte/perl-tk/issues/24)

As of 2019, Tcl/Tk for macOS Aqua is still undergoing major improvements. It is recommended to use the latest version of Tk Aqua available, if possible. The Tcl/Tk 8.5.9 installation included in macOS is not recommended; it is very old, and will be removed in a future version of macOS.

See notes for using Tcl/Tk Aqua, including macosx/README in the Tk source distribution, and [Tcl/Tk Aqua FAQ](https://wiki.tcl-lang.org/page/New+Tcl%2FTkAqua+FAQ).

Although Tcl/Tk prides itself on portability across different OSes and windowing systems (Aqua, X11, and Windows), it *exposes* rather than abstracts away certain details from windowing systems, such as the numbering of mouse buttons. Programs intending to be used on different windowing systems are then responsible for handling these differences. (Tcl/Tk 8.7 may eliminate some of these differences, but will require programs/libraries to adjust accordingly.)

Proper handling of these differences generally means paying attention to the value of `$widget->windowingsystem`. In recent Tk, its value is either `'aqua'`, `'x11'`, or `'win32'`. Existing Tk programs may have been written with certain assumptions about X11 and Windows that aren't true for macOS Aqua, or have erroneously assumed that the values of `$^O` and `$Tk::platform` are substitutes for `windowingsystem`. Keep in mind that on macOS, there is both Tk for Aqua and Tk for X11; `$^O eq 'darwin'` does not necessarily mean aqua is in use, and `$Tcl::pTk::platform  eq 'unix'` does not mean that X11 is in use. Review any occurrences of $^O and $Tk::platform in case they should be replaced with windowingsystem. The exact value of `windowingsystem` .

One major example is in handling mouse button presses. The numbering of mouse buttons and scrolling, for right-handed usage:

| windowingsystem | x11 | win32 | aqua |
| --- | --- | --- | --- |
| Left mouse button | 1 | 1 | 1 |
| Middle mouse button** | 2 | 2 | 3 |
| Right mouse button | 3 | 3 | 2 |
| Scroll up | 4 | Mousewheel | Mousewheel |
| Scroll down | 5 | Mousewheel | Mousewheel |
| Scroll left | 6 | Mousewheel* | Mousewheel |
| Scroll right | 7 | Mousewheel* | Mousewheel |
| Additional mouse buttons** | 8, 9, … | 4, 5, … | 4, 5, … |

Hotkey/accelerator bindings are a similar issue (Ctrl on win/…

\* To appear in Tk 8.6.10; unavailable in Tk 8.6.9 or earlier.
\** If available to applications, i.e. not set for use by the OS (e.g. Exposé/Mission control on macOS)
Any binding to the middle or right mouse buttons should be done using `if ($widget->windowingsystem eq 'aqua') {…} else {}`.

Since many modern mouse hardware, e.g. touchpads on laptops, does not provide a middle mouse button, it should be possible to perform any functionality without

Using the Mac's system menubar requires using Tk 8-style menus. The pre-Tk 8 approach of using packed menubuttons results in pop-up buttons being used, which looks very odd on macOS:

![Screenshot of Menubutton menu on Aqua](menubuttonmenu.png)