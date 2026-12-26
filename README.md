# letter-to-a-stranger
A Secret Letter to a Stranger | 300 illustrated winter letters from the ENGAGE.EU team, 2027

[Open the collection](https://sabrinakalinkova.github.io/letter-to-a-stranger/) · [Example letter](https://sabrinakalinkova.github.io/letter-to-a-stranger/l/150.html)

The public site contains 300 illustrated letters, text alternatives and social previews. No recipient data is included.

## Site files

The files in site/ are ordered binary segments of a static ZIP. To unpack, run the following in a fresh directory at the root of a clone.

    cat site/part??? > release.zip
    unzip release.zip -d public

The Pages workflow checks the archive checksum and verifies all 300 sets before publishing. To replace the collection, update all segments and the SHA-256 checksum in the workflow together.
