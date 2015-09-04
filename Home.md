Welcome to the mutex wiki!

1. Download and save repository.
2. cd /path/to/mutex.
3. export MUTEXFOLDER=$(pwd)

# Preprocessing Workflow:
## Convert maf files into mutation matrices
Preprocessed mutation data is under data, in the preprocessed folder.
    export MAFFILE=$MUTEXFOLDER/data/preprocessed/ACCBroadMAF.txt
    export OUTPUTFILE=$MUTEXFOLDER/data/SampleMatrix.m2
    cd $MUTEXFOLDER/preprocessing
    python maf2matrix.py -i $MAFFILE -o $OUTPUTFILE
This will create "SampleMatrix.m2" in the data section.

To append "loss" to each gene, run:
    python maf2matrix.py -i $MAFFILE -o $OUTPUTFILE -al 1

## Convert GISTIC files into mutation matrices
    GISTICFILE=$MUTEXFOLDER/data/preprocessed/ACCGISTIC.txt
    OUTPUTGAINLOSSFILE=$MUTEXFOLDER/data/SampleMatrix-gl.m2
    cd $MUTEXFOLDER/preprocessing
    python cna2matrix.py -i $GISTICFILE -o $OUTPUTGAINLOSSFILE -gl 1
This will append "gain" to genes that were gained and "loss" to genes that were lost.
SampleMatrix-gl.m2 should now appear in the data folder.

## Combine matrices
    MATRIXA=$MUTEXFOLDER/data/ACC_broad-som.m2
    MATRIXB=$MUTEXFOLDER/data/ACC_broad-cna-gl.m2
    COMBINEDMATRIX=$MUTEXFOLDER/data/ACC_broad-som-cna-gl.m2
    cd $MUTEXFOLDER/preprocessing
    python matrixreader.py -i $MATRIXA $MATRIXB -o $COMBINEDMATRIX



# Mutex Workflow:

3. Open MUTPARAMS.sh
4. Set MUTATIONMATRIXPATH to the path to /path/to/mutex/data/ACC_broad-som.m2
5. Set OUTPUTPREFIX to /path/to/mutex/output/ACC_broad-som
6. Set MINPERCENTILE to 10.
6. Run:
    ./run_mutex.sh
7. Output of Mutually Exclusive Pairs, Cooccurring Pairs, and mixed Triplets of various types should be written in /path/to/mutex/output.

### Optional:
* Set PATIENTFILE to /path/to/mutex/data/patientlist.plst
* Set GENELIST1 to /path/to/mutex/data/COSMICGenes.txt


# Postprocessing Workflow:


## Combine output pairs and triplets from different files. 
This will take the p-values for each pair from each of the files and list them out. It will also annotate which pairs are unique to each file.
    export FILE1=$MUTEXFOLDER/output/comet-run-Mpairs.tsv
    export FILE2=$MUTEXFOLDER/output/mutex-run-Mpairs.tsv
    export COMBINEDFILE=$MUTEXFOLDER/output/mutex-comet-combined-Mpairs.tsv
    export GENECOLUMNNAMES="Gene0 Gene1"
Each pair has a Gene0 and a Gene1. If integrating triplets, use GENECOLUMNNAMES="Gene0 Gene1 Gene2"
    export FILENICKNAMES="comet mutex"
These are optional shorter nicknames to use to annotate which p-values are from which file.
    cd $MUTEXFOLDER/postprocessing
    python edgeannotator.py -i $FILE1 $FILE2 -o $COMBINEDFILE -gcn $GENECOLUMNNAMES -n $FILENICKNAMES
The combined file and unique pairs to each file should be written to the output directory.

## Filter pairs by a certain column
    export FILE=$MUTEXFOLDER/output/comet-run-Mpairs.tsv
    export PVALUETHRESH=0.01
    export COLUMN=Probability
    export GENECOLUMNNAMES="Gene0 Gene1"
    export LIMITEDFILE=$MUTEXFOLDER/output/comet-run-Mpairs-limited.tsv
    cd $MUTEXFOLDER/postprocessing
    python limitedges.py -i $FILE -t $PVALUETHRESH -gcn $GENECOLUMNNAMES -o $LIMITEDFILE
comet-run-Mpairs-limited.tsv should now contain only pairs with a probability less than 0.01.



# Segmenting CopyNumberWorkflow (unfinished)

## Preliminary Segmentation
    GISTICFILE=$MUTEXFOLDER/data/preprocessed/ACCGISTIC.txt
    OUTPUTGAINLOSSFILE=$MUTEXFOLDER/data/SampleMatrix-gl.m2
    cd $MUTEXFOLDER/preprocessing
    python cna2matrix.py -i $GISTICFILE -o $OUTPUTGAINLOSSFILE -gl 1
This will append "gain" to genes that were gained and "loss" to genes that were lost.
SampleMatrix-gl.m2 should now appear in the data folder.

## Co-occurrence Segmentation
1. Set OLDMATRIX to 