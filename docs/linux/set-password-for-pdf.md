```sh
# Add password 'asdf' to input.pdf (stays unchanged) and save as output.pdf
pw="asdf"
qpdf --encrypt "$pw" "$pw" 256 -- input.pdf output.pdf
```
