If we want to describe a given metric and that this description is univocal,
we have to give enough information on the numerical experiment (or
simulation), the reference, the regridding method and the metric itself. We
have identified the following suite of keywords that could be able to fully identify a metric.

In the json files, at IPSL we want to have the keyword/value pairs. Example: "MetricName":"rms_xyt"
We would need to do this for all the keywords.

Concerning the different tracking dates, that would be a good point to agree on a given format for all the date provided in the json file.

Some elements (quoted with "!!!") necessitate more thoughts. As well, we could add more details on the respective grids of both the numerical experiment and the reference. Feedbacks and further discussions are welcome!



  * Description of the simulation

    * ModelActivity = project name (CMIP3, CMIP5…), or the type of simulation that we run at IPSL (PROD, DEVT or TEST) ; this is surely a keyword that has to be discussed

    * ModellingGroup = name of the modelling group (ex: IPSL, KNMI…); same names as in the CMIP5 tree

    * Model = model name (ex: HadGEM, CNRM-CM5...)

    * !!! MIPtable = Amon, Omon… we are not sure that the MIPtable has to be part of the indexation; maybe there is something more clever to be done

    * Experiment = the type of experiment (ex: historical, amip…)

    * SimName = the name of the numerical experiment of simulation (ex: r1i1p1, mysimname1…)

    * ModelFreeSpace = a custom comment to add some more information that can be helpful to document some details on the simulation

    * Login = for us at IPSL, login on which the simulation has been ran

    * Center = for us at IPSL, name of the computing center

    * SimTrackingDate = date of the creation of the file (end of the simulation or update)

  * Description of the reference

    * !!! RefActivity = if there is one, the project associated with the reference (obs4mips…)

    * RefName = the reference name (ex: ERAInterim, CERES-EBAF, AIRS…)

    * !!! RefType = what type of reference is it ? (ex: reanalysis, in-situ, satellite…) (should we merge RefActivity and RefType ?)

    * RefTrackingDate = date of creation of the file (a date that gives a possibility to track down an update)

    * RefFreeSpace = a custom comment to add some more information ; maybe not needed but say it's rather cheap to add it.

  * Description of the regridding

    * RegridMethod = the regridding method that has been used to do the model/reference comparison (bilinear, ESMF, None…)

    * GridName = the name of the grid (ex: regular, gaussian, ORCA, None…)

    * !!! GridResolution = the effective average horizontal grid resolution (ex: 2x2) or the number of grid points and vertical levels (ex: 96x96x39) ; at the moment we provide a tuple, ex: ( 96, 96 ). Should we rather go for a character chain?

  * Description of the metric:

    * Period = period on which the metric is calculated (ex: 1980-01-01_2005-12-31)

    * MetricName = name of the metric (ex: RMSE, corr, ENSO_Metrics_1…)

    * MetricReferenceArticle = explicit ; example: "Gleckler et al. 2009"

    * DataType = the type of data we are using (ex: “SE” for a seasonal cycle, “TS_MO” for a monthly time series, “Ann” for the annual mean…)

    * DomainName = the name of the domain we are working on (ex: Globe, NHEX, MyCustomDomain…)

    * Region = we have to decide whether we use region or domain to provide the information if we are working on land surface, ocean or global

    * GeographicalBounds = the geographical limits of the domain (if it is a lon x lat domain) (ex: 20.00E_120.00E_20.00S_20.00N)

    * Variable (if more than one variable => separate them with a _: t2m_slp; if incorrect/insufficient, leave the field empty and find an explicit and unique MetricName)

    * MetricFreeSpace = a custom comment to add some more information

    * Result = explicit

    * P-value = the p-value of the associated statistical test (ex: 2.e-16, 0.002, None…)

    * 95signifThreshold = the threshold value of the statistic corresponding to the 95% significance level (ex: the value of the correlation coefficient that is significant at 95% for the related number of dof)

    * MetricContactExpert = the email of the contact, in general the developer of the metric (Ex: Jean-Louis.Dufresne@lmd.jussieu.fr)

    * MetricTrackingDate = date of calculation of the metric

