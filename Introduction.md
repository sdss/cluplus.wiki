# Recursive config file loading

## cluplus.configloader.Loader
Using _!include YOUR_CONFIG_FILE_ in your master config file (eg: [[lvmnps_dli.yml | https://github.com/sdss/cluplus/blob/0b6f5937b4832aa63a8b9f0d287ede83cadec19c/tests/proto/etc/lvmnps/lvmnps_dli.yml]]) one or more config files (eg: [[lvmnps_dli_1.yml | https://github.com/sdss/cluplus/blob/0b6f5937b4832aa63a8b9f0d287ede83cadec19c/tests/proto/etc/lvmnps/lvmnps_dli_1.yml]] & [[lvmnps_dli_2.yml | https://github.com/sdss/cluplus/blob/0b6f5937b4832aa63a8b9f0d287ede83cadec19c/tests/proto/etc/lvmnps/lvmnps_dli_2.yml]]) are loaded relative from the path of the master config file (eg: [[lvmnps_dli.yml) | https://github.com/sdss/cluplus/blob/0b6f5937b4832aa63a8b9f0d287ede83cadec19c/tests/proto/etc/lvmnps/lvmnps_dli.yml]] to the specified json node.

    ---- snip ----
    switches:
        DLI_NPS_01: !include lvmnps_dli_1.yml
        DLI_NPS_02: !include lvmnps_dli_2.yml
    ---- snip ----

Just use a named parameter _loader_ while instancing the Actor, see [[ here | https://github.com/sdss/cluplus/blob/0b6f5937b4832aa63a8b9f0d287ede83cadec19c/tests/proto/actor/actor.py#L66]]

    from clu.actor import AMQPActor
    from cluplus.configloader import Loader

    AMQPActor.from_config(config, loader=Loader, *args, **kwargs)

# RPC style actor client
Most of the examples from here are using the actor from [lvmtan](https://github.com/sdss/lvmtan#quick-start) and [lvmpwi](https://github.com/sdss/lvmpwi#quick-start)

## Actor prerequisits

Before using the clu+ client an extra actor command to retrieve the supported commands of the actor is needed, 
see [here](https://github.com/sdss/cluplus/blob/0b6f5937b4832aa63a8b9f0d287ede83cadec19c/tests/proto/actor/commands/__init__.py#L9)


    from clu.parsers.click import command_parser
    from cluplus.parsers.click import __commands

    command_parser.add_command(__commands)

Another important point is to get the exception handling right, its mandatory to use _command.fail_,
an even better way is to define exceptions and return them.

    class ProtoActorError(Exception):
        """A custom core ProtoActor exception"""
        pass

    class ProtoActorAPIError(ProtoActorError):
        """A custom exception for API errors"""
        pass

    ---- snip -----

    command.fail(error=ProtoActorAPIError())

Then on the client side the exceptions can be handled by exception type and no error string parsing has to be done.

    try:
        await my_proxy.call_something()

    except ProtoActorAPIError as ex:
        pass


## Asyncio command calls
### Lets create two proxies inside asyncio code
Always use try-exception blocks !

    try:
        amqpc = AMQPClient(name=f"should.be.unique.proxy")
        await amqpc.start()

        lvm_sci_pwi = Proxy(amqpc, "lvm.sci.pwi")
        await lvm_sci_pwi.start()

        lvm_sci_foc = Proxy(amqpc, "lvm.sci.foc")
        await lvm_sci_foc.start()

    except Exception as e:
        amqpc.log.error(f"Exception: {e}")

### First contact
    try:
        # sequential
        await lvm_sci_pwi.ping()
        await lvm_sci_foc.ping()

        # parallel
        await invoke(
            lvm_sci_pwi.ping(),
            lvm_sci_foc.ping()
        )

    except Exception as e:
        amqpc.log.error(f"Exception: {e}")
        
### Send parameters
#### Basic parameters int, float, string, bool
       
        await lvm_sci_pwi.setEnabled(True)
        await lvm_sci_foc.moveRelative(10, "DEG")
  
With cluplus >= 0.0.18 strings are automatically quoted internally with shlex.quote() so spaces and quotes shouldnt do any harm,

        await proto_proxy.send_a_string("°#~ !% \" ' ")

except if a string is already quoted.

        await proto_proxy.send_a_string('"!% \' " "')

#### Parameters used as click options
Sending parameters as click options is without prepending _--_, which is done internally

        lvm_sci_pwi.offset(ra_add_arcsec=10)

#### Complex parameters
This can be accomplished implementing your own click.ParamType and json, see [here](https://github.com/sdss/cluplus/blob/ab89c95676acfabce87fda161a77fe75ccaa536d/tests/proto/actor/commands/complex_data_with_jsonstring.py)

**WARNING**: Don't use single quotes ' in strings, json can handle that quite well, but the click parser goes bananas.

         l = [1,2,3,4]
         d = {'a"': 10, "b": 20}
         m = ["Hello there", 3, 0.815, {'D': 4711, 'e': "88"}]

         await proto_proxy.sendData(l, d, m)

#### Filling the fits header

         fits_list = [ \
             ['CRPIX1',               535.384, "x-coordinate of reference pixel"], \
             ['CRPIX2',                536.67, "y-coordinate of reference pixel"], \
             ['CRVAL1',    8.561000000000E+03, "first axis value at reference pixel"], \
             ['CRVAL2',    0.000000000000E+00, "second axis value at reference pixel2"] \
         ]

         await proto_proxy.fitsStyleData(fits_list)

On the Actor side it can be used to create a basecam.CardGroup

        from basecam import CardGroup

        @command_parser.command("fitsStyleData")
        @click.argument("data", type=JsonStringParamType())
        async def extraFitsData(command: Command, data):

            cg = CardGroup(data)

#### Numpy types with json pickle
Alternative way of transfering complex data, eg: numpy array's, see [here](https://github.com/sdss/cluplus/blob/8eec4bde7c4c1d80c91af897a63d5f5b911cffba/tests/proto/actor/commands/complex_data_with_jsonpickle.py#L57).

         bright = np.rec.array([(1,'Sirius', -1.45, 'A1V'),
                              (2,'Canopus', -0.73, 'F0Ib'),
                              (3,'Rigil Kent', -0.1, 'G2V')],
                              formats='int16,a20,float32,a10',
                              names='order,name,mag,Sp')

         await proto_proxy.bigData(pickle(bright))


### Reply parameters
clu+ only returns the body from the final reply: _replies[-1].body_, errors are handled through exceptions.
#### with reply dictionary

        rc = await lvm_sci_pwi.isReachable()
        # not a really good thing to do, if the key names change, the schema doesnt help.
        isReachable = rc["Reachable"]

#### with unpack()

        # with one return parameter, good to go
        isReachable = unpack(await lvm_sci_pwi.isReachable())

        # multiple returns, can be tricky you do have to know the number and order of the parameters.
        pos, unit = unpack(await lvm_sci_foc.getDeviceEncoderPosition())

        # multiple returns with key filter
        pos = unpack(await lvm_sci_foc.getDeviceEncoderPosition(), "DeviceEncoderPosition")

        # retrieve radec & field angle 
        ra, dec, pa = unpack(await lvm_sci_foc.status(), "ra_j2000_hours", "dec_j2000_degs", "field_angle_here_degs")

        # retrieve data from multiple calls.
        pos, ra, dec = unpack(
                           await invoke(
                                     lvm_sci_foc.getDeviceEncoderPosition(),
                                     lvm_sci_pwi.status()),
                      "DeviceEncoderPosition", "ra_j2000_hours", "dec_j2000_degs")

### Callback
While command(s) are running its possible to get status updates.

        from logging import DEBUG
        amqpc.log.sh.setLevel(DEBUG)

        def callback(reply):
             if CommandStatus.code_to_status(reply.message_code) == CommandStatus.DONE:
                  amqp.log.debug(f"DONE {reply.sender}: {reply.body}")
             else:
                  amqp.log.debug(f"BUSY {reply.sender}: {reply.body}")
                  
    
        await lvm_sci_foc.moveToLimit(-1, callback=callback)

### Handling errors from invoke

1. When several commands are run with _invoke_ some or all can fail, if there is an error it throws an exception _cluplus.exceptions.ProxyPartialInvokeException_ and the return values and errors are added to the exception as a list.

        try:
                await invoke(
                    lvm_sci_pwi.ping(),
                    lvm_sci_foc.ping()
                )

        except ProxyPartialInvokeException as ex:
                # returns either data or an exception, check with isinstance(..., Exception)
                pwi_rc, foc_rc = ex.args

1. Sometimes you dont want to have an exception, this can be done with a named call parameter _return_exceptions=True_,
then the return values and errors can be parsed afterwards.

       pwi_rc, foc_rc = await invoke(
                            lvm_sci_pwi.ping(),
                            lvm_sci_foc.ping()
                            return_exceptions=True
                        )

### Non-blocking calls

Sometimes its necessary to have a way to call commands without waiting until it is finished, maybe you wanna call extra commands while a long running is going on. Therefore non-blocking commands are added with the prefix _nowait__

1. In an asyncio enviroment you can do:

        fsci  = await lvm_sci_pwi.gotoRaDecJ2000(ra, dec, nowait=True)
        fskye = await lvm_skye_pwi.gotoRaDecJ2000(ra, dec, nowait=True)
        fskyw = await lvm_skyw_pwi.gotoRaDecJ2000(ra, dec, nowait=True)
        fspec = await lvm_spec_pwi.nowait_gotoRaDecJ2000(ra, dec)

        # do something

        await fsci
        await fskye
        await fskyw
        await fspec

1. Can be combined with callback, good for UIs who dont care for command completion.

        from logging import DEBUG

        amqp.log.sh.setLevel(DEBUG)

        def callback(reply):
              amqp.log.debug(f" {CommandStatus.code_to_status(reply.message_code)} {reply.sender}: {reply.body}")

        await lvm_spec_pwi.gotoRaDecJ2000(ra, dec, nowait=True, callback=callback)

## Classic command calls
Another feature of clu+ is to use it outside of the asyncio loop, the classic way. There are only some minor differences with the asyncio usage:
### No await - never

    try:
        amqpc = AMQPClient(name=f"should.be.unique.proxy")
        # we do not start the client, it will be done by the proxy.

        lvm_sci_pwi = Proxy(amqpc, "lvm.sci.pwi")
        lvm_sci_pwi.start()

        # ... or in one line
        lvm_sci_foc = Proxy(amqpc, "lvm.sci.foc").start()

    except Exception as e:
        amqpc.log.error(f"Exception: {e}")

### First contact
Sequential calls are the same without await.

      try:
          lvm_sci_pwi.ping()
          lvm_sci_foc.ping()
  
      except Exception as e:
          amqpc.log.error(f"Exception: {e}")

### Parallel calls 
Calls to Commands in parallel with invoke have to be prepended with _async__, otherwise the commands will be run sequentially. I have chosen the prepend _async__ over an extra named parameter.

        invoke(
            lvm_sci_pwi.async_ping(),
            lvm_sci_foc.async_ping()
        )

The rest is more less the same as with the asyncio commands from before, except non-blocking calls.

## Notes
* In the classic mode for every command it opens/closes a connection to the actor, so it is a little slower, maybe this should be fixed with a python thread.
* Dont mix asyncio & classic mode proxies, it will not work.
* Maybe using [types.SimpleNamespace](https://docs.python.org/3/library/types.html#types.SimpleNamespace) converting the AMQReply directly into an object instead of returning a dict: _reply["SOMEKEY"]_ vs _reply.somekey_. Best way whould be an option _object_hook_ for _AMQPClient_ passing to _json.loads_ in _AMQPReply_.

        class AMQPReply(object):
             """Wrapper for an `~aio_pika.IncomingMessage` that expands and decodes it.
             ...
             json.loads(self.message.body.decode(), object_hook=lambda d: SimpleNamespace(**d))
