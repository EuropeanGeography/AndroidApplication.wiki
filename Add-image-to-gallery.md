All images are stored in `assets/countryphotos/<ISO 3166-1 alpha-2 country code>/` folder.

1. Add image in folder mentioned above and rename it to `<highest_number + 1>.<image_extension>`
1. Create `<highest_number + 1>.json` file - ALWAYS fill author field except cases when image is in public domain and author is not known and ALWAYS fill the `description_en`. For your language, you can add description with `description_<ISO 639-1 language code>` tag.

    ```json
    {
      "description_en": "Wallenstein Palace, seat of the Senate",
      "description_cs": "Valdštejnský palác, sídlo senátu",
      "author": "",
      "public_domain": true
    }
    ```