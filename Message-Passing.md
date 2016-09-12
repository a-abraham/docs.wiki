There is a one to one correspondence between application's invocation of ```fi_send```, ```fi_recv```, and a ```gnix fab_req```.
This article cover basic messaging passing.

## gnix_send ##
1. Basic Sanity checking 
 * Check that EP has a send_cq
 * Check that size of send is lower than GNIX_INJECT_SIZE (With FI_INJECT flag present)
 * Check FI_TRIGGER   ??

2. Determine whether the send is short(eager) or long(rendezvous). 
 * `rendezvous = len >= ep->domain->params.msg_rendezvous_thresh;`
 * If rendezvous, a ```memory descriptor``` must be registered.

3. Get Virtual Channel
4. Allocate Fab Request
5. Populate Fab Request 
 * FI_TAGGED changes req->msg.tag
 * rendezvous changes req->msg.send_info[0].mem_hndl
 * FI_INJECT
     * Does some stuff
6. Initiate ```gnix_vc_queue_tx_req```