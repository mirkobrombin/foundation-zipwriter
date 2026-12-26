# zipwriter

Writes zip archives. The package `zip` reads them.

- `New` begins an archive. `Add` puts a file in it, `AddFolder` a folder and `AddLink` a symbolic link.
- `Options` hold how hard to compress, the rights on Unix, the time and a note. `Usual` returns the common ones, and the
  same files make the same archive with them, byte for byte.
- `Finish` ends the archive and returns it. `Take` returns what is ready before that, so a large archive can go to a
  file or a network connection while it grows.

Files that do not get smaller are stored as they are. Names that lead out of the folder, such as `../x` or `/etc/x`, and
names that are there already are refused. Archives of more than 4 GB or 65535 files are written as ZIP64. Nothing is
encrypted, and each file must fit in the memory. Works on Linux, with zlib.

## Use

```
dependency octets ^0.1.5 registry foundation
dependency zipwriter ^0.1.0 registry foundation
```

```foundation
import octets
import zipwriter

fn report(words String) Result<octets.Octets, zipwriter.Error> {
    var to = zipwriter.New()
    var options = zipwriter.Usual()
    options.Time = 1767225600
    const data = octets.FromText(words)
    to.Add("report/summary.txt", data, options) else reason {
        return .Err(reason)
    }
    options.Mode = 493
    const script = octets.FromText("#!/bin/sh\nless summary.txt\n")
    to.Add("report/show", script, options) else reason {
        return .Err(reason)
    }
    .Ok(to.Finish())
}
```

The tests read the archives back with the package `zip`. The module `zipfile` of Python and Info-ZIP's `unzip` have read
them too, one with files behind the first 4 GB included.

## License

MIT OR Apache-2.0.
