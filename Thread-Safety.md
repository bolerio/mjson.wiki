The mJson library is **not** thread safe. A thread-safe drop-in implementation can be provided through a custom factory, but the default implementation assumes a single threaded use. 

The best way to avoid multi-threading issues is to copy a JSON structure for use in another thread via the <code>dup</code> method.