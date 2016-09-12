There is a one to one correspondence between application's invocation of ```fi_send```, ```fi_recv```, and a ```gnix fab_req```.
This article cover basic code flow through gnix_send and gnix_recv

## gnix_send ##
1. Basic Sanity checking 
 * Check that EP has a send_cq
 * Check that size of send is lower than GNIX_INJECT_SIZE (With FI_INJECT flag present)
 * Check FI_TRIGGER  

2. Determine whether the send is short (eager) or long (rendezvous). If the message is longer than the rendezvous threshold SMSG cannot be used, so both send and receive must handle this case differently.
 * `rendezvous = len >= ep->domain->params.msg_rendezvous_thresh;`
 * If rendezvous, a ```memory descriptor``` must be registered.
3. Get Virtual Channel
4. Allocate Fab Request
5. Populate Fab Request.  (***Expand on this***)
 * If FI_TAGGED  req->msg.tag
 * If rendezvous  req->msg.send_info[0].mem_hndl
 * If FI_INJECT
     * Does some stuff (***expand here***)
6. Initiate ```gnix_vc_queue_tx_req```  This attempts to initiate a TX request.  If the TX queue is blocked (due to low resources or a FI_FENCE request), the request is scheduled to be sent later.

## gnix_recv ##
1. Basic Sanity Checking 
 * Check EP has recv_cq
 * Check msg_recv_allowed or tagged_recv_allowed
 * gnix_msg_addr_lookup   (***expand on this***)
2. gnix_msg_queues  (***expand here*** )
3. Acquire lock
4. Look for a matching receive request
5. Populate Local Fields
6. Check if using Peek/Claim,Discard (P/C/D) matching flags
    (FI_DISCARD, FI_PEEK)
7. Determine what kind of receive request was received, rendezvous or eager?

### Eager
1. Send length is truncated to receive buffer size
2. Data is copied from eager msg to receive buffer (***expand here***)
3. Generate recv completion
4. If using FI_MULTI_RECV another space is left in the receive buffer. Go back to step 7 from previous section and proceed again.
5. gnix_fr_free

### Rendezvous  
TODO
### P/D/C 
TODO