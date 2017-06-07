# musl not glibc

Removing the extra bulk of glibc and having the JVM just link to musl (the Alpine / busybox native C library) is a time and size saver. I'm currently working with the OpenJDK Portola project and have [successfully](https://twitter.com/delitescere/status/865569339512045568) used my Alpine Java 8 JDK (with glibc) image to [bootstrap](https://gist.github.com/delitescere/d80c6782cb8d1b6f987dbcb9488f58ca) build an Alpine Java 10 JDK (with musl). 

# Jigsaw

With Jigsaw comes a lot of options to make even smaller Java containers for Docker. This will probably mean this image becomes as much a build-time component (removing unused modules based on each Java application) as a runtime one.

Lots of research going on here.

# No operating system

When initially discussing this project with Brian Goetz and Georges Saab, the (over-the-horizon) potential to remove the container OS (Alpine) and even for the JVM to implement the dockerd interfaces was raised.

I suspect this won't even be a thing until 2020 ;-)
