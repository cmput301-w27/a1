### Assignment: TileRecall - A Quick Memory Game App

# **Learning Objectives:**

-   Create a simple, interactive mobile application using Android, Kotlin,
    and Jetpack Compose.
-   Demonstrate an understanding of object-oriented programming (OOP) through
    appropriate use of classes, objects, encapsulation, and separation
    of concerns.
-   Apply object-oriented analysis and design principles to structure the 
    application's implementation.
-   Document an object-oriented design using Unified Modeling Language
    (UML).

# **Problem Description:**

Develop an Android app called **YOURCCID-TileRecall** (e.g.,
kennyw-TileRecall) that challenges users to remember a sequence of tiles. 
The app should display a 3x3 grid of tiles. When the user starts a game, a 
sequence of five tiles lights up one at a time. After the sequence is shown,
the user must tap the same tiles in the same order. The app records each 
attempt with the generated sequence, the user's input, whether the attempt 
was correct, and the timestamp. The app also displays a summary of the 
user's attempts during the current session.

1.  Features:
    -   **Preset Tile Buttons:** A 3x3 grid of tile buttons numbered 1 through
        9. 
    -   **Sequence Display:** When the user starts a game, the app should
        display a short sequence by visually changing the colour of one tile
        at a time. 
    -   **Logging Functionality:**  Each completed attempt records the generated
        tile sequence, the user's input, whether the attempt was correct, and 
        the current timestamp.
    -   **Gameplay Summary:** Users can view a simple summary, including the
        total number of attempts, the number of correct attempts, and
        the number of incorrect attempts. 
    -   **User-Friendly Interface:** The app must provide a simple and
        attractive user interface to enhance ease of use.
    -   **Note:** Your app does not need to have a database with database
        persistence. Session persistence is fine.

2.  Deliverables:

    1.  **Code Base:**
        -   Complete Android Studio project and compiled APK.
        -   Each class must be properly commented to describe its
            purpose, design rationale, and any outstanding issues.
    2.  **Video:**
        -   A demonstration video (max 3 minutes) **using Android Studio's  
            built in record function** showing the app\'s
            core functionalities without audio. It should illustrate how
            to start a game, repeat the tile sequence, and view the
            attempt summary.
        -   **Note**: The video file must be 50 MB or less. Lower the recording 
            resolution if necessary.
    3.  **System Documentation:**
        -   A UML class diagram detailing the app\'s object-oriented
            design. Include notes on each class\'s main
            responsibilities.      
        -   Name the app's main screens and major composable functions 
            in the UML diagrams, showing how they are related. 
        -   Use appropriate classes to manage game state, gameplay logic,
            and attempt history. These responsibilities should be separated
            from the user interface.
        -   Use a vector graphics editing tool; hand-drawn UMLs will not be accepted.

3.  Demonstration Actions:

    1.  Open the app from the launcher.
    2.  Show the start screen with the start option and the 
        attempt summary.
    3.  Start a game. 
    4.  Show that the tile sequence lights up one tile at a time.
    5.  Wait for the sequence to finish.
    6.  Repeat the sequence correctly using the tile buttons.
    7.  Return to the start screen.
    8.  Show that the successful attempt was logged.
    9.  Start another game.
    10.  Repeat the sequence incorrectly.
    11. Return to the start screen.
    12. Show that the attempt summary has updated with the correct and
        incorrect attempts.

4.  Hints

    This is a description of the core functionality. Often, problem
    statements from users lack details. As you are prototyping a design,
    you may uncover other behaviors that have not been specified, but
    make sense in the context and intent of the application. For
    example, think about how someone might effectively use your
    application. It is up to you to decide what functions your design
    will need, based on the given problem description and valid
    assumptions, in discussion with your users (the TAs and instructor).
    You should consider asking the customer (the instructor) what they
    want to see. While you may discuss your design with other students,
    the code and documentation must be your own work.

    Code from publicly available sources may be used within reason and
    only if their licenses permit so. Always fully cite to give proper
    credit to the original developers in the source code and in the
    system documentation. For example, in citing a work, at least state:
    from whom, the date of publication, license, and URL. Do what is
    required by its license.

    The TAs will be inspecting your code, so \"major\" commented-out
    experiments should be cleaned up so that the code is readable. 

    Do not skimp on the UML class diagrams in the system documentation.
    For neatness and readability, diagrams should be created or drawn
    using a vector graphics editing tool and exported in a common,
    non-lossy graphics format.

    Jetpack Compose provides mechanisms such as ```remember``` for managing
    UI state. However, these should not replace properly designed classes
    and objects for the app's core functionality. Game logic and game
    state should be separated from the user interface. 

    Besides addressing the problem correctly, your app **must** 
    demonstrate an understanding of object-oriented programming (OOP).
    Use appropriate classes, objects, and methods with clearly defined 
    responsibilities. Your design will be evaluated on its use of 
    object-oriented principles, such as separation of concerns and
    information hiding. 

    The UML class diagram must reflect your implementation and provide
    evidence of these design decisions. 
    
    Simply producing a functioning application without demonstrating 
    appropriate object-oriented design may result in reduced marks. 

5.  Losing Marks

    You may lose marks for any of the following:

    -   **files not in properly named subdirectories**
    -   missing compiled binary APK file for the app
    -   failure to separate game logic and game state from the user interface
    -   cannot run the app after install
    -   cannot distinguish CCID from the app name
    -   cannot view files without specialized tools
    -   lossy compression used in image file(s) for UML (e.g., JPEG)
    -   video not recorded using the Android Emulator screen recorder
        - The video should **ONLY** show the Android Emulator. Your code should not be visible.
          Recording with a 3rd party application or your phone will result in marks
          being deducted
    -   video file exceeding 50 MB
    -   inadequate or improper citations
    -   using RAR archive format
    -   inadequate acknowledgement of AI use or failure to provide AI transcripts when requested

    These are brown M&M rules.

6.  Submission Procedure:

    -   Create a directory named **YOURCCID-TileRecall** (e.g.,
        kennyw-TileRecall) and include the following subdirectories:
        **code**, **video**, **doc**.
    -   Place the Android Studio project in the **code** directory.
    -   Include the APK file under
        **code/app/build/outputs/apk/debug/app-debug.apk**.
    -   Store the demonstration video in the **video** directory.
    -   Keep UML documentation in the **doc** directory.
    -   Zip the **YOURCCID-TileRecall** directory and upload.
    -   **NOTE:** If any of the above submission steps are not followed, then the misplaced file(s) will be considered "incomplete" and your grade reduced accordingly.
    -   We have included a bash script called `check_filename_a1.sh` that you can use to check the name of your zip file. Put the bash script in the same directory as the zip file, and then run it.

7.  Evaluation Criteria:

    **AI Use:** Students must follow the course syllabus regarding the citation and acknowledgement of AI-generated content. All AI transcripts related to the assignment must be recorded and stored 
    (as JSON/markdown). Students are responsible for all AI-assisted work they submit and must review, understand, and revise AI-generated output to ensure it is correct, concise, and human-readable. 
    Students must be able to explain their submitted work and provide evidence of their individual contributions and understanding when requested. Excessively verbose, unreviewed, or unexplained 
    AI-generated content is not acceptable.

    The submission will be assessed according to the following
    categories:

    -   **Excellent (8):** Functionality meets all requirements,
        intuitive UI, comprehensive UML, and a clear video
        demonstration.
    -   **Good (7):** Minor issues but overall functional and follows
        submission rules.
    -   **Satisfactory (5):** Runs, but noticeable issues; some
        requirements may be missing; UML is present but may be
        incomplete.
    -   **Unsatisfactory (4):** Significant issues affecting
        functionality or missing requirements.
    -   **Failure (0):** Incomplete submissions or missing vital
        components such as Videos, UML, or code.

    Excellent (8):

    -   The app is fully functional, meeting all the specified
        requirements.
    -   The user interface is intuitive, attractive, and responsive.
    -   The app follows the brown M&M rules.
    -   The UML documentation is comprehensive and accurately represents
        the object-oriented design
    -   The implementation demonstrates appropriate use of object-oriented
        programming principles
    -   The video demonstration clearly showcases all required actions,
        and the app performs flawlessly in the demo.
    -   The video is recorded directly from the Android Emulator, contains 
        no audio, and does not exceed 50 MB.
    -   Must have a Video
    -   Must have UML
    -   Must have Codebase

    Good (7):

    -   The app runs and performs the expected functionalities.
    -   The implementation demonstrates appropriate object-oriented
        design, with minor issues in class responsibilities or 
        separation of concerns.
    -   Minor issues may be present, such as a small bug or a slight
        deviation from the requirements.
    -   The user interface is satisfactory but may have some room for
        improvement.
    -   The app follows the brown M&M rules.
    -   The UML documentation is mostly complete but may have minor
        omissions.
    -   Must have a Video
    -   Must have UML
    -   Must have Codebase

    Satisfactory (5):

    -   The app runs, but there are noticeable issues affecting its
        stability or functionality.
    -   The implementation demonstrates some understanding of object-
        oriented design, but class responsibilities or separation of
        concerns may be poorly defined.
    -   Some requirements may be missing or not fully implemented.
    -   The user interface is functional but may lack polish or suffer
        from usability issues.
    -   The app may not fully adhere to the brown M&M rules.
    -   The UML documentation is present but may be incomplete or
        inaccurate.
    -   Must have a Video
    -   Must have UML
    -   Must have Codebase

    Unsatisfactory (4):

    -   Effort has been put into the assignment, but the app may not run
        well or may have significant functionality issues.
    -   The implementation demonstrates limited understanding of object-
        oriented design, with significant issues in class organization,
        responsibilities, or separation of concerns.
    -   Several requirements are missing or not implemented.
    -   The user interface may be confusing or challenging to use.
    -   The app may not follow the brown M&M rules.
    -   The UML documentation lacks essential components, is incomplete,
        or is inaccurate.
    -   Must have a Video
    -   Must have UML
    -   Must have Codebase

    Failure (0):

    -   The assignment is incomplete, lacking essential components such
        as UML documentation, video demonstration, or code.
    -   No submission is provided.
    -   Could be missing any one of these: Video, UML, Codebase
