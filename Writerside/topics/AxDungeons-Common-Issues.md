# Common Issues

### Memory Leaks
- The most common cause of this is a third party plugin that keeps worlds or chunks stored somewhere, even after the dungeon has already ended and the world should be removed from RAM, however this prevents it.
- To make sure that the issue is related to worlds, check using `/spark heapsummary`. If you see anything with an abnormally large size or a lot of instances, that can signal that something is wrong. The best is to compare this with a heap summary from a freshly restarted server, a few minutes after players have rejoined.
- If you are sure that you have a memory leak related to worlds, wait until the ram starts getting close to full and then run `/spark heapdump`. (this might freeze the server for 15-60 seconds)
- Once you have the heap dump, check the `plugins/spark` folder and look for a large file ending in `.hprof`. If you want us to take a look at it, send it to us. You will likely have to upload it somewhere, or if you want, open a ticket and we can also give you an SFTP server login, where you can use to upload it.