# Welcome to the linuxdevel rx_tools wiki!

Currently work in progress.. 

openwebrx is using rx_tools to stream samples from SoapySDR to openwebrx. In original openwebrx and rx_tools there are no ways of changing the center frequency after openwebrx has started up.

This version of rx_tools currently supports changing the center frequency while it is running. 

The way it works is that a client sends rx_tools a message with a new center frequency. rx_tools then change the center frequency and continues to stream samples.
Example on how to send a new center frequency to rx_tools is in file src/rx_sdr_ipc.c:

`/*
 * rx_sdr_ipc.c 
 * Starting point...
 */

#include <stdio.h> 
#include <sys/ipc.h> 
#include <sys/msg.h>
#include "mqueue.h"

int main(int argc, char **argv) {
	int qid;
        int rc;
        //char *msg = NULL;
        
        qid = mqueue_open();
        
        mqueue_flush(qid);
        
	rc = mqueue_send(qid, "CFREQ:120450000");

	if (rc) {
		fprintf(stderr, "mqueue_Send failed\n");
		exit(1);
	}
        
        return 0;
}`