Constants are defined in [`abp01-plugin-header.php`](https://github.com/alexboia/WP-Trip-Summary/blob/master/abp01-plugin-header.php) and the following can be overridden in `wp-config.php`.

| Constant | Type | Description | Default |
| --- | --- | --- | --- |
| `ABP01_VIEWER_SHORTCODE` | `string` | The shortcode used to include the viewer at any point in the blog post contents. | `'abp01_trip_summary_viewer'` |
| `ABP01_MAX_EXECUTION_TIME_MINUTES` | `int` | The maximum time to which the execution time limit can be raised when required. For instance, when uploading and processing a track. | `10` |
| `ABP01_DISABLE_MINIFIED` | `boolean` | Whether or not to disabled script and style minification. Not yet used. | `false` |
| `ABP01_TRACK_UPLOAD_CHUNK_SIZE` | `int` | The chunk size is the maxim file chunk, expressed in bytes, that can be uploaded in one sitting. If a file is larger than this size, it will be split in multiple chunks, which will be uploaded in sequence. | `102400` |
| `ABP01_TRACK_UPLOAD_MAX_FILE_SIZE` | `int` | The maximum size, in bytes, the the plug-in allows for the track file. That is, track files larger than this are rejected. | `max(wp_max_upload_size(), 10485760)` |