# requirements

Validation heavily use the functional Validated:
[Validated example](https://medium.com/@johnmcclean/a-simple-functional-java-validation-example-3d2504e97d99)


# Spec

[Validation spec](https://universitytasmania-my.sharepoint.com/:w:/g/personal/cameron_moloney_utas_edu_au/ERsuQDzDaotMpzEoP_8GtPYB7DI2ZgbJhx5KUtcMZRsxog?e=4%3ALpkYad&at=9&CID=683500fc-bf14-178f-5993-42298d06fc39)

# Overall 


File uploaded  pulled are saved in ```nrmn.staged_job``` and each line is saved as ```nrmn.staged_row```

# Process
## Raw Process 

Each successful raw validation return a  pair of  key value. 
 
 "diver" -> Diver(...) or
 "method" -> 1
etc... 

all combine become  ```Seq<Tuple2<String, Object>>``` which later become ```HasMap<String, Object>```.


the method ```toFormat`` in validation.process.RawValidation will transform the seq<tuple2<String, Object>> into a stagedFormaatedRow




```
 job.getROws().map(row -> 
    process.validate(row , RawValidators)
 ) 
```


# Validators
we have 4 types of validation:

Raw Validation: 
 first set of validatino run: run on each ```nrmn.staged_row`. this validation will check for mandatory  format check, entiy connection
  if a blocking raw validation failed. the process will not continue on the formatted validation.

Formatted Validation
  A succesfull raw validation  transform a StagedRow into a StagedFormattedRow. It has similar fields has the stagedRow but Typed (no  parsing needed)

Global raw validation
 for a given job, run on all stagedRow at once. 

Global Formatted valditation
 for a given job run on all stagedFormattedRow.


## Raw Validation:
   Most of the validation are parsing values or getting database entities. 
### Formating:
   * DateFormatValidation
   * BooleanFormatValidation
   * DoubleFormatValidation
   * IntegerFormatValidation
   * MeasureJsonValidation
   * OptionalBooleanFormatValidation // for boolean that can be Null
   * OptionalIntegerFormatValidation // for Integer that can be Null
   * TimeFormatValidation
### Entity:
   * DiverExists
   * ObservableItemExists
   * SiteCodeExists
   * SurveyExists
### Data: 
   * ATRCMethod7BlockCheck
   * BeforeDateCheck
   * Block0DataCheck
   * CoordinatesDataCheck
   * DirectionDataCheck
   * SpeciesNotFoundCheck
  
## Formatted Validation
* DebrisZeroObs
* MeasureBetweenL5l95
* MeasureUnderLmax
* Method3QuadratMax50
* SpeciesAbundanceCheck
* SpeciesBelongToMethodCheck
* SpeciesInvertSizing
* SpeciesNotSuperseeded
* TooOldFutureDate
* TotalCheckSum
* Within200MSiteCheck
## Global Raw Validation
* ATRCMethodCheck
* ATRCSurveyGroupComplete
* BaseMethodCheckRaw
* RLSMethodBlockAssociation
* RLSMethodCheck

## Global Formatted Validation
  * Method3QuadratsMissing
  * Method3QuadratsSum

