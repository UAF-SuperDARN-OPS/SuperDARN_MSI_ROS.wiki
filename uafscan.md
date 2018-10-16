uafscan information

## Variables
* char progid[80]
* char progname[256]
* char modestr[32]
* char *roshost
* char *droshost
* char *ststr
* char *libstr
* char *verstr
* char *beampattern
* int status
* int nerrors
* int exitpoll
* char logtxt[1024]
* void *tmpbuf
* size_t tmpsze
* int tnum    
* struct TCPIPMsgHost task[4]
* int *bcode
* int32_t scan_clrfreq_bandwidth_list[MAX_INTEGRATIONS_PER_SCAN];
* int32_t scan_clrfreq_fstart_list[MAX_INTEGRATIONS_PER_SCAN];
* int32_t scan_beam_number_list[MAX_INTEGRATIONS_PER_SCAN];
* int32_t nBeams_per_scan = 0;
* int current_beam, iBeam;
* int sync_scan; /* time sync of integration periods/ beams */
* int time_now,  time_to_wait; /* times in ms for period synchronization */
* int *scan_times;  /* scan times in ms */
* int ptab[8] - The pulse sequence table
* int lags[LAG_SIZE][2] - The lag sequence table
* int scnsc
* int scnus
* int total_scan_usecs
* int total_integration_usecs
* struct timeval t0,t1;
* int elapsed_secs
* int default_clrskip_secs
* int startup
* int cnt
* void* argtable[] - A list of all the argument structs
* cp     = 9000;    /*unused Alaska cpid, will be reset below  */
* intsc  = 7;
* intus  = 0;
* mppul  = 8;
* mplgs  = 23;
* mpinc  = 1500;
* dmpinc = 1500;
* nrang  = 75;
* rsep   = 45;
* txpl   = 300;
* nbaud  = 1;

## Functions
### main
