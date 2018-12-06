Nomenclature for CINPLA
-----------------------

**Axona**

``FILENAME``: "axona navn" e.g. `22031701`, ``DATE``: `220317`, ``SESSION``:
`01`, ``SUBJECT``: subject-id e.g. `1704`, ``ACTION-ID`` is thus ``SUBJECT-DATE-SESSION``.

**Open Ephys**

``FOLDERNAME``: e.g. `1704_2017-05-13_13-52-26_03`, ``DATE``:
`2017-05-13_13-52-26`, which is automatically shortened to `130517`, ``SESSION``:
`03`, ``SUBJECT``: subject-id e.g. `1704`, ``ACTION-ID`` er thus ``SUBJECT-DATE-SESSION``

**NWB file structure and exdir**

An action is stored in a folder named after the ``ACTION-ID``. In this folder
you will find ``main.exdir`` containing ``acquisition``, ``general``, ``analysis``,
``processing``. The ``acquisition`` contains all the raw data from your measuring
instrument, ``processing`` contains extracted data which is and shall be processed.
Finnaly, in the ``analysis`` folder, you will find figures etc. after analysis
is perfomed.