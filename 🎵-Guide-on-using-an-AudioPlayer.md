# The Android MediaPlayer

ℹ️ The MediaPlayer class of Android is not used in Klangfang, but it is a good starting point to undestrand how a media player works.

## States of the MediaPlayer
**States:** Idle → Initialized → Prepared → Started/Paused/PlaybackCompleted → Stopped

When you create a new [MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer.html), it is in the *Idle* state. At that point, you should initialize it by calling [setDataSource()](https://developer.android.com/reference/android/media/MediaPlayer.html#setDataSource(android.content.Context,%20android.net.Uri)), bringing it to the *Initialized* state. After that, you have to prepare it using either the [prepare()](https://developer.android.com/reference/android/media/MediaPlayer.html#prepare()) or [prepareAsync()](https://developer.android.com/reference/android/media/MediaPlayer.html#prepareAsync()) method. When the [MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer.html) is done preparing, it enters the *Prepared* state, which means you can call [start()](https://developer.android.com/reference/android/media/MediaPlayer.html#start()) to make it play the media. At that point, as the diagram illustrates, you can move between the *Started*, *Paused* and *PlaybackCompleted* states by calling such methods as [start()](https://developer.android.com/reference/android/media/MediaPlayer.html#start()), [pause()](https://developer.android.com/reference/android/media/MediaPlayer.html#pause()), and [seekTo()](https://developer.android.com/reference/android/media/MediaPlayer.html#seekTo(int)), amongst others. When you call [stop()](https://developer.android.com/reference/android/media/MediaPlayer.html#stop()), however, notice that you cannot call [start()](https://developer.android.com/reference/android/media/MediaPlayer.html#start()) again until you prepare the [MediaPlayer](https://developer.android.com/reference/android/media/MediaPlayer.html) again.

*From https://developer.android.com/guide/topics/media/mediaplayer*

## Further Reading
**MediaPlayer Tutorial**: https://www.tutorialspoint.com/android/android_mediaplayer.html

# ExoPlayer
This is the audioplayer library that we use in Klangfang. It has numerous advantages over the standard MediaPlayer class. You can use this guide to understand the basics. Then head over to https://exoplayer.dev/ for more information.

## Term definitions
- `RenderersFactory` creates renderers for timestamp synchronized rendering of video, audio and text (subtitles)
- `TrackSelector` is responsible for selecting from the available audio, video and text tracks 
- `LoadControl` manages [buffering](https://www.computerlexikon.com/was-ist-buffer) of the player
- `SimpleExoPlayer` is the most basic form of the ExoPlayer
- `PlayerView`: ExoPlayer comes with built-in UI that you can use. You can integrate this in your layout file. It includes Player controls and a VideoView
- `PlayerControlView`: Is a built-in UI Component that just includes the Player Controls (Play, Pause, Skip and Seek). It can be customized to one’s needs.

They all have to be defined in the `onCreate` method.

## Build a basic ExoPlayer
### Set up an instance of SimpleExoPlayer in your java file
ℹ️ Remember to declare this in the `onCreate` method

```
// Find the playerView in the layout
PlayerView playerView = findViewById(R.id.player_view);

// Set up default loadControl, trackSelector and Renderer
// This is needed for every ExoPlayer instance
DefaultLoadControl control = new DefaultLoadControl();
TrackSelector trackSelector = new DefaultTrackSelector();
RenderersFactory factory = new DefaultRenderersFactory(this);

// Now create an instance of SimpleExoPlayer and pass it the previously created things
audioPlayer = ExoPlayerFactory.newSimpleInstance(this, factory, trackSelector, control);

// Pass the audioPlayer Instance to the player layout view. 
The player logic is now conected to the layout and should be visible, when you start the app
playerView.setPlayer(audioPlayer);
```

### Create a MediaSource
ℹ️ This is the file that you want to play

```
// Parse the String, so that it is recognized as an uri, not a string
Uri uri = Uri.parse("link url");

// Create a new MediaSource
MediaSource mediaSource =
    new ExtractorMediaSource.Factory( 
    new DefaultHttpDataSourceFactory("exoplayer-test")).
    createMediaSource(uri); //pass the uri to the method
```

### Prepare the player
ℹ️ When the player is prepared, it is ready to be used. This means you can hit play, pause and so on. We don't need to do anything else, because the ExoPlayer and the PlayerView recognize user input like play and pause automatically!

```
// Prepare the player, passing it the mediaSource that you created earlier
audioPlayer.prepare(mediaSource);
```

## Custom Player Controls
### Include only the Play and Pause Button
ℹ️ For Klangfang, we usually only need the play and pause buttons. We can replace the `PlayerControlView` from the ExoPlayer Library by providing a custom xml layout file with the same name: `exo_player_control_view.xml`

```
<!-- Use Frame Layout as the root tag, to wrap the Buttons -->
<FrameLayout
xmlns:android="http://schemas.android.com/apk/res/android"
android:layout_width="match_parent"
android:layout_height="match_parent">

<!-- We use ImageButtons because we only display Icons
    We need one for the play button and one for the pause button -->
<ImageButton android:id="@id/exo_play"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_gravity="center"
    android:background="@color/exo_edit_mode_background_color"
    style="@style/ExoMediaButton.Play"/>

<ImageButton android:id="@id/exo_pause"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/exo_edit_mode_background_color"
    android:layout_gravity="center"
    style="@style/ExoMediaButton.Pause"/>

</FrameLayout>
```

Next we can add the `PlayerControlView` to our layout file by including the appropriate view tag

```
<!-- Use show_timout to control, if the Play/Pause buttons should be fadet out -->
<com.google.android.exoplayer2.ui.PlayerControlView
android:id="@+id/player_control_view"
app:layout_constraintTop_toTopOf="parent"
app:show_timeout="0"
android:layout_width="match_parent"
android:layout_height="match_parent">
</com.google.android.exoplayer2.ui.PlayerControlView>
```

# Resources
## Almost Beginnerfriendly Tutorial
https://codelabs.developers.google.com/codelabs/exoplayer-intro/#0

## ExoPlayer Documentation
https://exoplayer.dev/