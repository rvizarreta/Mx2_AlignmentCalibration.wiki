The following steps might be confusing if you are doing it for the first time. It is not hard and require almost none previous training, but if you have issues understanding don't hesitate to reach out!

The options file is where we specify what algorithms you want when you run a job. It is located in `/minerva/app/users/{USER}/cmtuser/Minerva_v22r1p1_2x2/Tools/DaqRecv/options/Nearline_2x2.opts`. This file is constantly changing, so it is a bit hard to keep track of it when you copy it from another person's local environment. When I run this for the first time, I got multiple errors saying that files were not found. The simple solution is that you open the file from the person you are copying from and compare it to yours line by line. You will notice it is almost the same, just with some additional lines of code. You should copy this additional line to your options file and make sure the paths are set to your repository and not the one from the person you are copying. You may also realize that some of these paths point to `/minerva/data` and not to `/minerva/app`. This is because we use both paths to store different things:

* `/minerva/data` is used to store files and histograms.
* `/minerva/app` is used to store macros/code.

At this point you may already have change the paths to your work area (or environment, or repository, whatever you want to call it). However, you may have noticed that you don't have these files/folders! instead of creating them, just cp them from the person you are taking as reference. Make sure you copy them in the same location as the paths indicate. Use `pwd` to verify the location.

As a sample, our options file look like:

```opts
//-----------------------------------------------------------
// Nearline.opts
//-----------------------------------------------------------
#include "$MINERVAOPTS/MinervaApplication.opts"


//------------------------------------------------------------
// Geometry selection ------- PICK ONE ONLY
//-----------------------------------------------------------
//For 2x2 MINERvA geometry
DetectorDataSvc.DetDbLocation = "$MINERVA_GEOMETRY/MINERVA2x2.xml";
//For original MINERvA geometry
//DetectorDataSvc.DetDbLocation = "$MINERVA_GEOMETRY/MINERVA.xml";
//------------------------------------------------------------

// Load Dlls and services to use
//------------------------------------------------------------
ApplicationMgr.DLLs     += { "DaqRecv" };
ApplicationMgr.DLLs     += { "Histogramatron" };
ApplicationMgr.DLLs     += { "MinervaUtils" };


//------------------------------------------------------------
// Algorithms to run
//------------------------------------------------------------
ApplicationMgr.TopAlg    = {                             // TopAlg: THESE ARE THE ALGORITHMS THAT GET RUN
                     "BuildRawEventAlg"                  // Unpacks raw data to some digitize format
                   , "DecodeRawEvent/ExtractHeader"      // Consider this as low level that converts from 0-1s to hits and stuff.
                   , "DAQHeaderHistos"
                   , "GaudiSequencer/FilterSequence" };  // Very confusing, see down to see.

FilterSequence.Members   = { "GaudiSequencer/pdstlSequence"   // Is this a pedestal trigger? NO
                   , "GaudiSequencer/linjcSequence"           // Is this light injection? NO
                   , "GaudiSequencer/numibSequence" };        // Is this NUMI beam? YES

pdstlSequence.Members    = { "TriggerTypeFilter/PdstlFilter"
                   , "Prescaler/PdstlPrescaler"
                   , "DAQHeaderHistos/PdstlDAQHeaderHistos"
                   , "DecodeRawEvent"
                   , "OccupancyPlots/PdstlOccupancyPlots"
                   , "ElectronicsMapAlg"
                   , "PedestalFinder"
                   , "DSTWriterAlg/LinjcDSTWriter" };

linjcSequence.Members    = { "TriggerTypeFilter/LinjcFilter"
                  , "Prescaler/LinjcPrescaler"
                   , "DAQHeaderHistos/LinjcDAQHeaderHistos"
                   , "DecodeRawEvent"
                   , "ElectronicsMapAlg"
                   , "OfflinePedSup/LinjcPedSup"
                   , "MaxPEGainAlg"
                   , "OccupancyPlots/LinjcOccupancyPlots"
                   , "DSTWriterAlg/LinjcDSTWriter" };

numibSequence.Members    = { "TriggerTypeFilter/NumibFilter"
                   , "Prescaler/NumibPrescaler"
                   , "DAQHeaderHistos/NumibDAQHeaderHistos"
                   , "DecodeRawEvent"                        // Thing that unpacks it
                   , "OfflinePedSup"
// ALYSIA ADDED THE NEXT 2 lines for v97 reconstructed data
// WOULD BE NICE TO BETTER UNDERSTAND THEM AND POSSIBLY DISABLE THEM FOR 2x2
                   , "RecoverQlowAlg"
                   , "TransientStoreCleaner"                 // Until this point everything was just electronics addresses with ADC counts.
                   , "RawToDigitAlg"                         // Where calibration is applied. Very important for us.
                                                             // From this point everything is module and strip number and energy.
                   , "ChronoBuncherAlg"                      // Looks in time and time slices the data.
                   , "ClusterFormationAlg"                   // Core workhorse reco algorithm.
//                skipping reco for now since it won't work
                   , "LongTrackFinderAlg"                    // Core workhorse reco algorithm.
                   , "PrimaryVertexAndTrackBuilder"          // Build the tracks into the neutrino event (in our case rock muons)
                   , "PrimaryTrackProngAlg"                  // Build the tracks into the neutrino event (in our case rock muons)
                   , "RockMuonCalibrationAlg"                // Selects the rock muons and spits out of the ntuple.
// THE NEXT LINE WAS COMMENTED OUT IN THE REPO
//                 , "DigitFilterEventAlg"
                   , "NumbersPerGate"
                   , "ElectronicsMapAlg"
//                 , "DiscrimPlotAlg"
                   , "OccupancyPlots/NumibOccupancyPlots"
// ALYSIA CUTTING THIS SINCE IT WONT APPLY TO 2x2
//                 , "VetoPlotAlg"
// Cutting this out since not running reco yet
//                   , "TracksPlotAlg"
                   , "DiscriminatorsAlg"
                   , "DSTWriterAlg/NumibDSTWriter"
                   };

ApplicationMgr.TopAlg   += { "HistogramSaver" };


//------------------------------------------------------------
// Input file and event selection
//------------------------------------------------------------
// note that the raw data file comes from the current dir since it has been copied there by Condor...
BuildRawEventAlg.InputFileName = "$SWAP_AREA/${ETPATTERN}_RawData.dat";

BuildRawEventAlg.PrintFreq  = 1;
BuildRawEventAlg.FirstEvent = 1;

ApplicationMgr.EvtSel       = "NONE";
// ALYSIA CHANGED THIS TO SPEED IT UP
//ApplicationMgr.EvtMax       = 50;
ApplicationMgr.EvtMax       = -50;        // Number of events, right now 50 events

//--------------------------------------------------------------
// Output files
//--------------------------------------------------------------
//Added the option to write out stuff to my (Carlos) minerva/data area so I don't clog the swap area (or accidentally over$

//HistogramSaver.Outputfile = "$SWAP_AREA/${ETPATTERN}_Histos.root";
//LinjcDSTWriter.OutputFile = "$SWAP_AREA/${ETPATTERN}_LinjcDST.root";
//NumibDSTWriter.OutputFile = "$SWAP_AREA/${ETPATTERN}_DST.root";

HistogramSaver.Outputfile = "/minerva/data/users/rvizarr/MINERvA_2x2/Histos/${ETPATTERN}_Histos.root";
LinjcDSTWriter.OutputFile = "/minerva/data/users/rvizarr/MINERvA_2x2/LinjcDST/${ETPATTERN}_LinjcDST.root";
NumibDSTWriter.OutputFile = "/minerva/data/users/rvizarr/MINERvA_2x2/${ETPATTERN}_DST_pass5.root";

//MaxPEGainAlg.OutfileName = "$SWAP_AREA/${ETPATTERN}_gain_table.dat";
//MaxPEGainAlg.ProblemChannelFileName = "$SWAP_AREA/${ETPATTERN}_problemchannels.dat";
//MaxPEGainAlg.HVFileName = "$SWAP_AREA/${ETPATTERN}_tunedHVs.dat";

MaxPEGainAlg.OutfileName = "/minerva/data/users/rvizarr/MINERvA_2x2/other/${ETPATTERN}_gain_table.dat";
MaxPEGainAlg.ProblemChannelFileName = "/minerva/data/users/rvizarr/MINERvA_2x2/other/${ETPATTERN}_problemchannels.dat";
MaxPEGainAlg.HVFileName = "/minerva/data/users/rvizarr/MINERvA_2x2/other/${ETPATTERN}_tunedHVs.dat";

///--------------------------------------------------------------
// Algorithm options
//--------------------------------------------------------------
BuildRawEventAlg.UseET              = false;
BuildRawEventAlg.WaitForBank        = 120; // Time (in seconds) to wait for a bank in file. For offline work set it to 0. $

ExtractHeader.DumpDAQHeader         = true;
ExtractHeader.DumpFPGAFrames        = false;
ExtractHeader.DumpRawDigits         = false;
ExtractHeader.DecodeADCBanks        = false;
ExtractHeader.DecodeDiscriminators  = false;
ExtractHeader.RequireObjects        = { "/Event/DAQ/MinervaRawEvent" };

DAQHeaderHistos.RequireObjects      = { "/Event/DAQ/Header" };

FilterSequence.ModeOR               = true;
FilterSequence.RequireObjects       = { "/Event/DAQ/Header" };

DecodeRawEvent.DumpDAQHeader        = false;

PdstlPrescaler.PercentPass          = 100;
LinjcPrescaler.PercentPass          = 50;
NumibPrescaler.PercentPass          = 100;

//Pdstl sequence
//----------------------------------------------------------------
//PedestalFinder.AllOutFileName = "$SWAP_AREA/pedestal_table_dirty_overwrite.dat";
//PedestalFinder.ScrubbedOutFileName = "$SWAP_AREA/pedestal_table_overwrite.dat";
PedestalFinder.AllOutFileName = "/minerva/data/online_processing/swap_area/pedestal_table_dirty_overwrite.dat";
PedestalFinder.ScrubbedOutFileName = "/minerva/data/online_processing/swap_area/pedestal_table_overwrite.dat";
PdstlOccupancyPlots.RawDigitLocation = "DAQ/RawDigits";

//Linjc sequence
//----------------------------------------------------------------
LinjcPedSup.PedSupToolName              = "GainPedSupTool";

MaxPEGainAlg.PedSupToolName             = "GainPedSupTool";

// not sure why these were being set directly.
//MaxPEGainAlg.MinHits                    = 200;
//MaxPEGainAlg.OccCountFraction           = 200;

ToolSvc.GainPedSupTool.NSigmaThreshold  = -5.0; // to effectively turn off suppression, set threshold to -10.0 sigma
// ALYSIA CHANGED THIS
ToolSvc.GainPedSupTool.UseFile          = true;
//ToolSvc.GainPedSupTool.UseFile          = false;
//ToolSvc.GainPedSupTool.InputFile        = "$SWAP_AREA/pedestal_table.dat";
// current file for 2x2 minerva
ToolSvc.GainPedSupTool.InputFile        = "/minerva/data/online_processing/swap_area/pedestal_table.dat";
// next line is input file for original minerva config
//ToolSvc.GainPedSupTool.InputFile        = "/minerva/app/users/admarino/nearlinetest/MV_00025366_0002_numip_v09_180404064$
LinjcOccupancyPlots.RawDigitLocation = "DAQ/SupDigits";

LinjcDSTWriter.WriteDAQHeader           = true;
LinjcDSTWriter.WriteFPGAs               = true;
LinjcDSTWriter.WriteRawDigits           = true;
LinjcDSTWriter.WriteIDDigits            = false;
LinjcDSTWriter.WriteODDigits            = false;
//LinjcDSTWriter.WriteVetoDigits          = true;
LinjcDSTWriter.WriteVetoDigits          = false;
LinjcDSTWriter.WriteBeamData            = false;
LinjcDSTWriter.WriteIDClusters          = false;
LinjcDSTWriter.WriteODClusters          = false;
LinjcDSTWriter.WriteTracks              = false;
LinjcDSTWriter.WriteVertices            = false;
LinjcDSTWriter.WriteMinos               = false;
LinjcDSTWriter.WriteInteraction         = false;
LinjcDSTWriter.WriteMCIDDigits          = false;
LinjcDSTWriter.WriteMCODDigits          = false;
LinjcDSTWriter.RawDigitLocation         = "DAQ/RawDigits";
LinjcDSTWriter.NumModules               = 120;
LinjcDSTWriter.SaveFrequency            = 10;

//Numib sequence
//----------------------------------------------------------------
ToolSvc.PedSupTool.NSigmaThreshold  = 3.0; // to effectively turn off suppression, set threshold to -10.0 sigma
// get an error about SupDigits  if this is true
ToolSvc.PedSupTool.UseFile          = true;
// but if is is false, get an error about curl_easy_perform() failed: Couldn't connect to server
//ToolSvc.PedSupTool.UseFile          = false;
//ToolSvc.PedSupTool.InputFile        = "$SWAP_AREA/pedestal_table.dat";
// old minerva pedestal
//ToolSvc.PedSupTool.InputFile        = "/minerva/app/users/admarino/nearlinetest/MV_00025366_0002_numip_v09_1804040640_Ra$
// new 2x2 pedestal
ToolSvc.PedSupTool.InputFile        = "/minerva/data/online_processing/swap_area/pedestal_table.dat";
//ToolSvc.PedSupTool.ConnectionString = "mysql://fnalmysqlprd.fnal.gov:3336;schema=conditions;user=minerva_read;dbname=CAL$

// ALYSIA CHANGED THIS for v97 data since it complained
//RawToDigitAlg.DigitLocation         = "DAQ/SupDigits";
RawToDigitAlg.DigitLocation         = "DAQ/RecDigits";

// ALYSIA CHANGED THIS SINCE WE DON'T HAVE GAIN CALIBRATIONS FOR 2X2 YET
// AND FIBER ATTENUATIONS ARE PORBABLY WORNG, ETC
RawToDigitAlg.DoCalCharge           = true;
RawToDigitAlg.DoCalPE               = true;
//RawToDigitAlg.DoClearFiberAtten     = true;
//RawToDigitAlg.DoWLSBaggieAtten      = true;
//RawToDigitAlg.DoCalCharge           = false;
//RawToDigitAlg.DoCalPE               = false;
RawToDigitAlg.DoClearFiberAtten     = false;
RawToDigitAlg.DoWLSBaggieAtten      = false;
RawToDigitAlg.DoStripAtten          = false;
RawToDigitAlg.DoCalTime             = false;
RawToDigitAlg.DoCalStrip            = false;
RawToDigitAlg.DoPeToEnergy          = true;


ToolSvc.GetCalCharge.Algorithm      = "trilin_use_defaults";


ToolSvc.GetCalPE.UseFile            = true;
// ALYSIA CHANGED THIS
//ToolSvc.GetCalPE.InputFile          = "$SWAP_AREA/current_gain_table.dat";
//ToolSvc.GetCalPE.InputFile          = "/minerva/data/online_processing/swap_area/current_gain_table.dat";
//Noe's "hacked" gain table to temporarily fix MS04 issue
ToolSvc.GetCalPE.InputFile          = "/minerva/app/users/noeroy/test_pc/raw_data/current_gain_table.dat";
// ALYSIA changed this to turn off strip2strip and time slewing since
// didn't know where the files are
//ToolSvc.GetStripResponse.UseFile    = true;
ToolSvc.GetStripResponse.UseFile    = false;
ToolSvc.GetStripResponse.InputFile  = "$SWAP_AREA/s2s.dat";
ToolSvc.GetCalEnergy.UseDefaults    = true;
//ToolSvc.TimingCorrections.UseFile   = true;
ToolSvc.TimingCorrections.UseFile   = false;
ToolSvc.TimingCorrections.TimeSlewingFitParametersFile = "$SWAP_AREA/time_slewing.dat";
ToolSvc.TimingCorrections.ElectronicsOffsetsFile = "$SWAP_AREA/timing_offsets.dat";

NumibDSTWriter.WriteDAQHeader       = true;
NumibDSTWriter.WriteFPGAs           = true;
//NumibDSTWriter.WriteRawDigits       = true;
NumibDSTWriter.WriteRawDigits       = false;
NumibDSTWriter.WriteIDDigits        = true;
NumibDSTWriter.WriteODDigits        = true;
//NumibDSTWriter.WriteVetoDigits      = true;
NumibDSTWriter.WriteVetoDigits      = false;
NumibDSTWriter.WriteBeamData        = false;
NumibDSTWriter.WriteIDClusters      = true;
NumibDSTWriter.WriteODClusters      = true;
// no tracks yet
//NumibDSTWriter.WriteTracks          = true;
NumibDSTWriter.WriteTracks          = false;
NumibDSTWriter.WriteVertices        = false;
NumibDSTWriter.WriteMinos           = false;
NumibDSTWriter.WriteInteraction     = false;
NumibDSTWriter.WriteMCIDDigits      = false;
NumibDSTWriter.WriteMCODDigits      = false;
NumibDSTWriter.RawDigitLocation     = "DAQ/SupDigits";
NumibDSTWriter.NumModules           = 120;
NumibDSTWriter.SaveFrequency        = 10;

//Histogram saver
//----------------------------------------------------------------
HistogramSaver.ResetHistos = false;
HistogramSaver.ListHistos  = false;
HistogramSaver.SaveHistos  = true;
HistogramSaver.SaveFreq    = 10;


//---------------------------------------------------------------------------
// Output level 1=VERBOSE, 2=DEBUG, 3=INFO, 4=WARNING, 5=ERROR, 6=FATAL
//---------------------------------------------------------------------------
// MessageSvc.OutputLevel Assigned in Top/MinervaConf/options/MinervaApplication.opts
// Reassignment generates a WARNING - I disable it
//MessageSvc.OutputLevel                             = 4;

//was 3
BuildRawEventAlg.OutputLevel                       = 3;
//was 4
ExtractHeader.OutputLevel                          = 4;
//were all 4
PdstlPrescaler.OutputLevel                         = 4;
LinjcPrescaler.OutputLevel                         = 4;
NumibPrescaler.OutputLevel                         = 4;
//first was 4, rest were already 5
PedestalFinder.OutputLevel                         = 4;
DecodeRawEvent.OutputLevel                         = 5;
OfflinePedSup.OutputLevel                          = 5;
RawToDigitAlg.OutputLevel                          = 5;
ChronoBuncherAlg.OutputLevel                       = 5;
DigitFilterEventAlg.OutputLevel                    = 5;

// below added by ADM for debugging, looks like they were all 5 already at the time I copied
ClusterFormationAlg.OutputLevel                    = 5;
LongTrackFinderAlg.OutputLevel                     = 1;
ElectronicsMapAlg.OutputLevel                      = 5;
DiscrimPlotAlg.OutputLevel                         = 5;

VetoPlotAlg.OutputLevel                            = 5;
TracksPlotAlg.OutputLevel                          = 5;
DiscriminatorsAlg.OutputLevel                      = 5;

PrimaryVertexAndTrackBuilder.OutputLevel           = 1;
PrimaryTrackProngAlg.OutputLevel                   = 5;
RockMuonCalibrationAlg.OutputLevel                 = 1;
ToolSvc.LongTrackFormation.OutputLevel             = 2;

LinjcDSTWriter.OutputLevel                         = 5;
NumibDSTWriter.OutputLevel                         = 5;
//first two were 4, changed pedSupTool to 5, and plex to debug mode (2), to check where it's grabbing it from.
ToolSvc.PedSupTool.OutputLevel                     = 4;
ToolSvc.MinervaPlexModel.OutputLevel               = 4;
ToolSvc.PedOutlierTool.OutputLevel                 = 5;
//These were all 3
ToolSvc.PEDCALTool.OutputLevel                     = 3;
ToolSvc.FEBCALTool.OutputLevel                     = 3;
ToolSvc.GAINCALTool.OutputLevel                    = 3;
ToolSvc.ATTENCALTool.OutputLevel                   = 3;
//first two were already 6, next three were 4
ToolSvc.GetCalCharge.OutputLevel                   = 6;
ToolSvc.GetCalPE.OutputLevel                       = 6;
ToolSvc.GetCalTime.OutputLevel                     = 4;
ToolSvc.GetCalAttenuation.OutputLevel              = 4;
ToolSvc.GetStripResponse.OutputLevel               = 4;
ToolSvc.TrackAddClusters.OutputLevel               = 3;

ToolSvc.GateGoodBeamFilter.OutputLevel             = 5;
//was 4
HistogramSaver.OutputLevel                         = 4;


//----------------------------------------------------------------
// Gaudi auditors
//----------------------------------------------------------------
AuditorSvc.Auditors             += { "TimingAuditor" };
TimingAuditor.OutputLevel        = 3;

BuildRawEventAlg.AuditExecute    = true;
ExtractHeader.AuditExecute	 = true;
DAQHeaderHistos.AuditExecute     = true;

pdstlSequence.AuditExecute	 = true;
DecodeRawEvent.AuditExecute	 = true;
ElectronicsMapAlg.AuditExecute   = true;
PedestalFinder.AuditExecute	 = true;

linjcSequence.AuditExecute	 = true;
LinjcPedSup.AuditExecute         = true;
MaxPEGainAlg.AuditExecute        = true;
LinjcOccupancyPlots.AuditExecute = true;
LinjcDSTWriter.AuditExecute	 = true;

numibSequence.AuditExecute	 = true;
OfflinePedSup.AuditExecute	 = true;
RawToDigitAlg.AuditExecute	 = true;
ChronoBuncherAlg.AuditExecute    = true;
DigitFilterEventAlg.AuditExecute = true;
NumbersPerGate.AuditExecute	 = true;
DiscrimPlotAlg.AuditExecute	 = true;
OccupancyPlots.AuditExecute	 = true;
VetoPlotAlg.AuditExecute         = true;
NumibDSTWriter.AuditExecute	 = true;

HistogramSaver.AuditExecute	 = true;
```