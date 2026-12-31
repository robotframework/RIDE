.. container:: document

   `RIDE (Robot Framework
   IDE) <https://github.com/robotframework/RIDE/>`__ v2.2.5 is a new
   release with some enhancements and bug fixes. The reference for valid
   arguments is `Robot Framework <https://robotframework.org/>`__
   current version, 7.5.1. However, internal library code is originally
   based on version 3.1.2, but adapted for new versions.

   -  This version is the **last supporting Python 3.9**, and supports
      up to Python 3.14.
   -  There are some changes, or known issues:

      -  🐞 - Rename Keywords, Find Usages/Find where used are not
         finding all occurrences. Please, double-check findings and
         changes.
      -  🐞 - In Grid Editor, private keywords defined in test suites
         with **Name** setting, will show with error color even if used
         correctly in another local keyword.
      -  🐞 - RIDE **DOES NOT KEEP** Test Suites formatting or
         structure, causing differences in files when used on other IDE
         or Editors. The option to not reformat the file is not working.
      -  🐞 - The feature Auto-Save may cause a crash of RIDE in certain
         systems. This was experienced in AlmaLinux 9.6 with Gnome
         Unity, Python 3.13 and wxPython 4.2.3. The files are correctly
         saved, but RIDE closes. It is recommended to set the Auto-Save
         time as zero if this happens.
      -  🐞 - In Grid Editor, when showing settings, scrolling down with
         mouse or using down is not working. You can change to Text
         Editor and back to Grid Editor, to restore normal behavior.

   **New Features and Fixes Highlights**

   -  Improved auto-completion in Grid Editor. Text is replaced if
      selection starts with existing. Pressing **Shift** when selecting
      from list with **Return** or **TAB**, removes the library name
      prefix. For example: *SeleniumLibrary.Open Browser* becomes *Open
      Browser*.
   -  Fixed extra scrolling bars in Grid Editor.
   -  Fixed broken directory selection dialog when opening Test Suite
      directory on first RIDE execution after install.
   -  Fixed disappering Project Explorer tree elements, after editing
      directory elements (i.e. variable or keyword).
   -  Fixed blank Project Explorer panel when docking. Long time
      existing issue.
   -  Fixed bad resizing of File Explorer content when opening Test
      Suites.
   -  Improved spaces detection in test suites reader.
   -  Fix selection of items (variables, test names, keywords) from
      Project Explorer and highlight at Text Editor.
   -  Fixed Tab spacing in Text Editor. When pressing tab the expected
      spaces were not written, causing failing steps.
   -  Changed Auto-Save to only save when user is not typing, and if
      code is in error show message in status bar.
   -  Applied STC_LEX colorization on Code Editor (external files
      editor).

   **The minimal wxPython version is, 4.0.7, and RIDE supports the
   current version, 4.2.5, which we recommend.**

   *Linux users are advised to install first wxPython from .whl package
   at*
   `wxPython.org <https://extras.wxpython.org/wxPython4/extras/linux/gtk3/>`__,
   or by using the system package manager.

   The
   `CHANGELOG.adoc <https://github.com/robotframework/RIDE/blob/master/CHANGELOG.adoc>`__
   lists the changes done on the different versions.

   All issues targeted for RIDE v2.3 can be found from the `issue
   tracker
   milestone <https://github.com/robotframework/RIDE/issues?q=milestone%3Av2.3>`__.

   Questions and comments related to the release can be sent to the
   `robotframework-users <https://groups.google.com/group/robotframework-users>`__
   mailing list or to the channel #ride on `Robot Framework
   Slack <https://robotframework-slack-invite.herokuapp.com>`__, and
   possible bugs submitted to the `issue
   tracker <https://github.com/robotframework/RIDE/issues>`__. You
   should see `Robot Framework
   Forum <https://forum.robotframework.org/c/tools/ride/>`__ if your
   problem is already known.

   To install the latest release with
   `pip <https://pypi.org/project/pip/>`__ installed, just run

   .. code:: literal-block

      pip install --upgrade robotframework-ride==2.2.5

   to install exactly the specified release, which is the same as using

   .. code:: literal-block

      pip install --upgrade robotframework-ride

   Alternatively you can download the source distribution from
   `PyPI <https://pypi.python.org/pypi/robotframework-ride>`__ and
   install it manually. For more details and other installation
   approaches, see the `installation
   instructions <https://github.com/robotframework/RIDE/wiki/Installation-Instructions>`__.
   If you want to help in the development of RIDE, by reporting issues
   in current development version, you can install with:

   .. code:: literal-block

      pip install -U https://github.com/robotframework/RIDE/archive/develop.zip

   Important document for helping with development is the
   `CONTRIBUTING.adoc <https://github.com/robotframework/RIDE/blob/develop/CONTRIBUTING.adoc>`__.

   To start RIDE from a command window, shell or terminal, just enter:

   ::

      ride

   You can also pass some arguments, like a path for a test suite file
   or directory.

   ::

      ride example.robot

   Another possible way to start RIDE is:

   .. code:: literal-block

      python -m robotide

   You can then go to Tools>Create RIDE Desktop Shortcut, or run the
   shortcut creation script with:

   .. code:: literal-block

      python -m robotide.postinstall -install

   or

   .. code:: literal-block

      ride_postinstall.py -install

   RIDE v2.2.5 was released on 31/December/2026.

   .. rubric:: Happy New Year!
      :name: happy-new-year
