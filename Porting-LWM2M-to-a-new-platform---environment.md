# Porting Contiki-NG LWM2M to other OS:es
The Contiki-NG LWM2M implementation is possible to use without using uIP and Contiki-NG itself. This is useful in the case when using LWM2M over SMS or other non-IP based communication or when in need of a LWM2M stack in a OS where there is a IP/UDP stack.

## Requirement for supporting CoAP and LWM2M from Contiki-NG
There are basically two needed things for getting the CoAP and LWM2M stack working:
* periodic calls into a timer subsystem (the coap timer the is used for periodic maintenance) 
* handling input/output of the CoAP / LWM2M payload

## Needed by implementations for any other transport then uIP.

1. The coap timer needs to have a full implementation in order to keep all periodic activities working in CoAP and LWM2M. There is an example implementation in this repository that show how to implement coap timer on linux.

```c
  typedef struct {
  void     (* init)(void);
  uint64_t (* uptime)(void);
  void     (* update)(void);
} coap_timer_driver_t;
```

* init will be called to initialise the timer subsystem.
* uptime returns milliseconds since boot.
* update is called whenever the list of timers have changed if the implementation needs
  to setup scheduling of timer ISRs, etc to allow tickless operation.

2. The coap_endpoint needs to be implemented (support for the addressing using this specific transport)
```c
/* Copy the information in an endpoint */
void coap_endpoint_copy(coap_endpoint_t *destination,
                        const coap_endpoint_t *from);

/* Compare two endpoints */
int coap_endpoint_cmp(const coap_endpoint_t *e1, const coap_endpoint_t *e2);

/* Print the content of an endpoint */
void coap_endpoint_print(const coap_endpoint_t *ep);

/* Parse a string to an endpoint */
int coap_endpoint_parse(const char *text, size_t size, coap_endpoint_t *ep)

```

3. Finally there is need for a coap_transport

```c
/* Initialisation of the transport */
void coap_transport_init(void);

/* send a CoAP message to a specified endpoint */
void coap_send_message(const coap_endpoint_t *ep, const uint8_t *data,
                       uint16_t length);

/* Get the data-buffer for reception of packets */
uint8_t *coap_databuf(void);

/* Get length of the data in the buffer */
uint16_t coap_datalen(void);

/* Get the endpoint of a received CoAP packet */
const coap_endpoint_t *coap_src_endpoint(void);
```

Note that the CoAP transport also needs to call coap_receive() when a packet
arrived. Typically this will be like:

```c
  coap_receive(coap_src_endpoint(), coap_databuf(), coap_datalen());
```
