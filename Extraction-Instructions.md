## Download

    $ git clone git://github.com/dbpedia/extraction-framework.git

## Dump-Based Extraction

In the root directory run the following commands

    $ mvn clean install # Compiles the code
    $ cd dump
    $ ../run download config=download-config-file # Downloads the wikipedia dumps
    $ ../run extraction extraction-config-file # Extracts triples form the downloaded dumps

For _download-config-file_ & _extract-config-file_ you can either re-use existing files from the repository or adapt them to your needs
