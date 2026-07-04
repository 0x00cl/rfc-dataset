# RFC Processor for Hister

This python script processes rfc local mirror and creates a json file that can be imported into Hister

1. Clone the repo

    ```
    git clone https://github.com/0x00cl/rfc-dataset && cd rfc-dataset
    ```

2. Sync RFCs locally

    ```
    rsync -avz --delete --include='*.html' --include='*.json' --include='*.txt' --exclude='*' rsync.rfc-editor.org::rfcs my-rfc-mirror
    ```

3. Run the script
    ```
    uv run python process_rfcs.py
    ```

A file `rfcs.json` should have been generated.

4. Import into hister
    
    This might take a while.
    ```
    hister import rfcs.json
    ```

## LICENSE

This repository/script is licensed under GPL-3.0

The RFC documents are licensed under their own license ([IETF Trust Legal Provisions](https://trustee.ietf.org/documents/trust-legal-provisions/))