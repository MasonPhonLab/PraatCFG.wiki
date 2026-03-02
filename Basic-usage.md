The basic usage of the script at present is to pass in grammar and script command line arguments. A basic example can be run using the sample scripts in the `tests` folder.

```bash
python pcfg.py --grammar=praat_cfg_grammar.lark --script=tests/broken_for.praat
```

Running this command yields the following error:

```
__main__.MissingEndException: Missing endfor for for starting on line 2:
    for i from 3 to 8
```

This exception indicates that the for loop starting on line 2 did not have a matching `endfor` in the script.