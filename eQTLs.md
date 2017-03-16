Runing Plink

1. Generate Ped/Map files  
 run python script to convert key and strain distribution pattern into appropriate ped/map files.
`./files2PedMap.py markerKey.txt markerSet.txt hxb.rnaseq.rn6`    
 generate bed(different bed) file
`./plink --file pedmapfiles/hxb.rnaseq.rn6 --make-bed --noweb --map3 --no-parents --no-sex --no-pheno`  
  
2. Load SNPs into SNPS_NEW in DB.  
  Run EQTLLoader.java in EQTLLoader project.

3. Run runBacth.pl  
perl runBatch.pl brain brain.reconst.v1.rn6.txt plink.brain hxb.rnaseq.rn6 Rn 4 rn6 seq

4. Move SNPs

5. Move EQTLs