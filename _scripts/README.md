# CV generation

The downloadable CV is generated from `_scripts/generate_cv.py` and the paper metadata in `_posts/`. Its Press, awards, activities, patents, scholarships, and skills are maintained in the script. On macOS, install Python packages `reportlab` and `PyYAML`, then run:

```sh
python3 _scripts/generate_cv.py
```

The output is `assets/daegyulim_cv.pdf`. Review the generated PDF before publishing.
