# pathchk

> Yol adlarının geçerliliğini ve taşınabilirliğini denetle.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/pathchk-invocation.html>.

- Yol adlarının geçerli sistemde geçerli olup olmadığını denetle:

`pathchk {{yol1 yol2 ...}}`

- Yol adlarının daha geniş bir yelpazedeki POSIX uyumlu sistemlerde geçerli olup olmadığını denetle:

`pathchk -p {{yol1 yol2 ...}}`

- Yol adlarının tüm POSIX uyumlu sistemlerde geçerli olup olmadığını denetle:

`pathchk {{[-p -P|--portability]}} {{yol1 yol2 ...}}`

- Yalnızca boş yol adlarını veya baştaki tire işaretlerini (-) denetle:

`pathchk -P {{yol1 yol2 ...}}`
