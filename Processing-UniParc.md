Fetching UniParc

    wget 'ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/uniparc/uniparc_all.xml.gz'
    --2018-06-05 15:40:51--  ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/uniparc/uniparc_all.xml.gz
                 => ‘uniparc_all.xml.gz’
    Resolving ftp.uniprot.org (ftp.uniprot.org)... 141.161.180.197
    Connecting to ftp.uniprot.org (ftp.uniprot.org)|141.161.180.197|:21... connected.
    Logging in as anonymous ... Logged in!
    ==> SYST ... done.    ==> PWD ... done.
    ==> TYPE I ... done.  ==> CWD (1) /pub/databases/uniprot/current_release/uniparc ... done.
    ==> SIZE uniparc_all.xml.gz ... 104633836724
    ==> PASV ... done.    ==> RETR uniparc_all.xml.gz ... done.
    Length: 104633836724 (97G) (unauthoritative)

    100%[==========================================================================================================================>] 104,633,836,724 45.7MB/s   in 37m 25s

~100 Gb compressed.  Uncompress:
 
    gunzip uniparc_all.xml.gz

    721507845646 Jun  5 16:18 uniparc_all.xml

~700 Gb uncompressed