MOST 0.70 is the end of the line for new features and bug fixes for the zk136 target platform.  Workarounds for issues discovered since then can be documented and found here.

## Issues with php5.3

### Short array syntax used for image presets
Per https://github.com/Guite/MostGenerator/issues/942
In AbstractUploadHandler.php, function performFileUpload(), change

    $preset = new \SystemPlugin_Imagine_Preset('{module}_Shrinker', [
        'width' => $maxWidth,
        'height' => $maxHeight,
        'mode' => 'inset'
    ]);

to 

    $preset = new \SystemPlugin_Imagine_Preset('GSRA_Shrinker', array(
            'width' => $maxWidth,
            'height' => $maxHeight,
            'mode' => 'inset'
          ));