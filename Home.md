# C++ Game FileSystem

This library is designed to provide a game (or prototype application) with a simplified API for filesystem work.

When throwing together an application rapidly, or starting out on a game (even if it's just a toy project), filesystem access isn't exactly fun.  `boost::filesystem` and `std::filesystem` both exist, and provide implementations that *mostly* cover the bases; there edge cases depending on the underlying format, missing support, and silent points of failure.  This library aims to do better, providing a level of support for certain platforms.