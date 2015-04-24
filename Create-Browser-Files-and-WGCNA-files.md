run an edited version of RNA2Ensembl.pl for the database This matches a loaded GTF file transcripts to Ensembl and adds annotations to the RNS_Transcript_Annot table.

`perl RNA2Ensembl.pl 3 totalRNA Mouse`
params are:
rna_dataset_id- for database running on
transcript category
organism

Load WGCNA modules into DB.

`perl match_RnaSeqTC_to_genes2.pl /Volumes/Data/WGCNA/LXS_Nov_2014/PStoCollapsedTransciptClusterKey_edit.csv /Volumes/Data/WGCNA/LXS_Nov_2014/moduleMembership.csv 1`

Edit script for database version and to handle transcript/gene naming inconsistencies.
list of probe set to transcript clusters file
transcript clusters to modules file
WGCNA dataset id from DB

`perl generateModuleFiles.pl /usr/share/tomcat/webapps/PhenoGen/tmpData/modules/test/ 1 3 Mm "db:dsn:string" db_user db_password /data2/WGCNA/LXS_Nov_2014/adjMatrices`
`perl generateMiRModuleFiles.pl /usr/share/tomcat/webapps/PhenoGen/tmpData/modules/test/ 1 3 Mm "db:dsn:string" db_user db_password`
`perl generateGOModuleFiles.pl /usr/share/tomcat/webapps/PhenoGen/tmpData/modules/test/ 1 3 Mm "db:dsn:string" db_user db_password`

params are:
Output directory
WGCNA_Dataset_id
RNA_dataset_id
Organism
Database dsn
Database User
Database password

Generate Eigengene eQTLs(script on server /data2/smahaffey/plink)
perl runBatchMod.pl brain 2 HXB.brain.ME.plinkdata.txt hxb.brain hxb.bxh.rn5 Rn 1


Generate DB cache files
perl generateGDBCache.pl path/rn78_p1.txt 0 no no no

params:
File listing Ensembl IDs one per line
start position in the file allowing you to cancel and resume
testing? pass test to generate image of each gene page
generate detail cached files? pass detail to generate
generate the region first pass skip to skip generating