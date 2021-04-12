# Inlining

* Use .inl files 
* Use VG_INLINE instead of the inline keyword
* Use #if VG_ENABLE_INLINE to #include in .h and #if !VG_ENABLE_INLINE in .cpp

Such functions will be inlined in release builds but not in debug builds.
