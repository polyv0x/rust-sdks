---
webrtc-sys: patch
---

Destroy `RTPSenderVideoFrameTransformerDelegate`'s `transformation_queue_` on the caller's thread during `Reset()` to prevent self-joining `pthread_join` `EDEADLK` crashes during video sender teardown.
