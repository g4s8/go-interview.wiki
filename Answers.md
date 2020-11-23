What's wrong with code in `main.go`?
 - No error checks (`os.Remove()`, `os.Open()`, `os.Write()`)
 - Program exits with `0` status in case of error in `http.ListenAndServe()`
 - The port `8888` and out file `"/tmp/out.txt"` are hard-coded 
 - No need to get value of `req.URL` - redundant `*`, could be simplified to `req.URL.Query()`
 - "src" query parameter may not exist: `q["src"][0]`
 - `os.OpenFile` calls on each request - it's not efficient and slow, it's better to open only once
 - `fmt.Sprintf()` is not effective, could be replaced with `byte.Buffer`
 - `handler` struct passed to `ServeHTTP` by value, not by reference, `handler.cnt` is always `0` in `ServeHTTP`
 - File access and counter increments is not synchronized, it could be wrapped with mutex or replaced with chanel
 - File is not closed in goroutine

TBD...