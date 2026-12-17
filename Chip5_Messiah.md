# Chip5 Messiah

To start the next chip development, we will call it project Messiah.

---


## 13 Aug 2026

Since I have come up with the new compression algorithm, I will proceed the hardware implementation now, maybe also with the implementation of one-bit mode included.

But we need to consider the impact our threshold will have to our images, and when we convert the pixel values into binary, we need to know where 0.5 is.

And to add it on top, the pixel values are sent over in gray code.

| Rescombo| 000 |   |001|     | 010 |     | 011 |     | 100 |     | 101 |     | 110 |     | 111 |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| Gray| 000 |     | 001 |     | 011 |     | 010 |     | 110 |     | 111 |     | 101 |     | 100 |
| 001 |     | 0.13|     | 0.19|     | 0.25|     | 0.31|     | 0.38|     |0.44 |     | 0.50|     |
| 010 |     | 0.14|     | 0.21|     | 0.29|     | 0.36|     | 0.43|     |0.50 |     | 0.57|     |
| 011 |     | 0.17|     | 0.25|     | 0.34|     | 0.42|     | 0.50|     |0.59 |     | 0.67|     |
| 100 |     | 0.15|     | 0.23|     | 0.31|     | 0.38|     | 0.46|     |0.54 |     | 0.62|     |
| 101 |     | 0.17|     | 0.26|     | 0.35|     | 0.43|     | 0.52|     |0.61 |     | 0.69|     |
| 110 |     | 0.18|     | 0.27|     | 0.36|     | 0.45|     | 0.53|     |0.62 |     | 0.71|     |

---

Based the chart above, we should have different binarisation rule for different combo.

Combo 001:

100 -> 1, otherwise, 0.

---

Combo 010:

101, 100 -> 1, otherwise, 0.

---

Combo 011:

111, 101, 100 -> 1, otherwise, 0.

---

Combo 100:

111, 101, 100 -> 1, otherwise, 0.

---

Combo 101:


110, 111, 101, 100 -> 1, otherwise 0.

---

Combo 110:

110, 111, 101, 100 -> 1, otherwise 0.

So Ideally, 1-bit mode with a simple logic can only be applied to combo 101 and 110 (or maybe 111).

But other configurations would require different settings.


### The addition of Gray back to Binary

So it appears that for simple 3-bit gray code, conversion back to binary is relatively simple:

```verilog

assign bin[2] = gray[2];
assign bin[1] = gray[2] ^ gray[1];
assign bin[0] = gray[2] ^ gray[1] ^ gray[0];
```

So from this expression, it seems that we need only 2 xor gate for this conversion, it should be very simple.

I should add this into my compression module...



## 17 Aug 2026

I have now thought about it, and then realised that I could get the probably get the resistor combo from the front end. 

Will now start coding for the compression module.


## 18 Aug 2026

I raised my thought about this 1-bit mode to Jonny, and I think he is happy to have a fixed representation of 1 with binary values of 101, 110, 111 and 0 with 000, 001, 010, 011, 100. So long as the end user knows where exactly the resistor combo is.

And it has made my work a lot more easier now the hardware will be much simpler.




## 20 Aug 2026

I have drafted the very first version of my compression module, now it is under testing.

So far it seems the basic functions have been tested to be okay.

Will keep on testing for the edge case.

Since I found a case when internal incrementing reached 0x7fff, it might cause problem.

First of all, we have the register update as follow:

```

clock cycle  		:  		0        1        0        1        0        1        0
data valid 			:       1        0        1        0        1        0        1
silence cnt         :      7ffd     7ffe     7ffe     7fff    7fff      0001     0002

enc ready           :       0        0        0        0        1        0        0
enc data            :       0        0        0        0      8000       0        0
```

The clock is double the rate of the data, so we evaluate the equality at cycle 0, and update silence counter at cycle 1.

Therefore when it is repeating and reaches 7fff, we will have one cycle of alarm to output 0x8000 and return to wait state like above

And we noticed that there might be new data coming while we are in the state of alarm.

What if at this very edge case, the pattern broke while we are at alarm state?


```

clock cycle  		:  		0        1        0        1        0        1        0
data valid 			:       1        0        1        0        1        0        1
pix data            :       A        A        A        A        B        B        C
																Λ
																|


silence cnt         :      7ffd     7ffe     7ffe     7fff    7fff      0000     0000

enc ready           :       0        0        0        0        1        1        0
enc data            :       0        0        0        0      8000      000B      0

```

My solution is to still evaluate while in alarm state, if that pattern breaks right at alarm state, we jump straight back in push state. In the meantime, we will reset the silence counter.

So for the decoder end, it may see:   000A, 8000, 000B.

This should stand for the case that value A has repeated 32767 times after the original A and then followed by B.



If this pattern breaks right after the alarm cycle, we shall resume the normal wait state and then jump back to push, but in this case because the silence counter managed to wrap, we will reset it back to 1 instead of 0.


```

clock cycle  		:  		0        1        0        1        0        1        0        1
data valid 			:       1        0        1        0        1        0        1        0
pix data            :       A        A        A        A        B        B        C        C

																Λ
																|


silence cnt         :      7ffe     7fff     7fff     0001    0001      0001     0000     0000

enc ready           :       0        0        1        0        0        1        1        1
enc data            :       0        0       8000      0        0       8001     000B     000C

```

So this can be easily distinguished with a different encoding:  000A, 8000, 8001, 000B, 000C

This would stand for the case that A has repeated 32767 + 1 times after the original A and then followed by B and C.


But now I have a different case where when the module is in WAIT state and experiences disabling, it will jump straight back to push without exporting the time stamp.

## 24 Aug 2026

I have now finished building the compression module with the following logic and how the corner cases are handled:

---

### **3-bit mode**

1. Detecting pattern in 3-bit until it repeats. Unless it exports the raw data: {0, data}
2. When it starts repeating, meaning the previous export of data matches current data, repetition starts: e.g. B, A, A, A -> {0,B}, {0,A}, ...
3. When the repetition starts, the internal 15-bit counter shall also start incrementing. example for above: : 0, 0, 1, 2
4. Export both the new pattern and incremented count when pattern breaks.
5. If during silence, the internal count has reached 7fff, while the pattern continues, we reset the counter back to 1 while exporting special packet: 8000
6. If during silence, the internal counter is 7fff, and the new pattern stopped, we reset the counter back to 0.

Therefore for the following example:

```

clock cycle  		:  		0        1        0        1        0        1        0
data valid 			:       1        0        1        0        1        0        1
pix data            :       A        A        A        A        B        B        C
																Λ
																|


silence cnt         :      7ffd ->  7ffe     7ffe ->  7fff    7fff  ->  0000     0000

enc ready           :       0        0        0        0        0        1        1
enc data            :       0        0        0        0        0       ffff     000B

```

We shall export this sequence as: 0x000A, 0xFFFF, 0x000B


As for this edge case:

```

clock cycle  		:  		0        1        0        1        0        1        0        1
data valid 			:       1        0        1        0        1        0        1        0
pix data            :       A        A        A        A        B        B        C        C

																Λ
																|


silence cnt         :      7ffe  -> 7fff     7fff ->  0001    0001      0001     0000     0000

enc ready           :       0        0        0        1        0        1        1        1
enc data            :       0        0        0       8000      0       8001     000B     000C

```


For decoder, we shall have: 0x000A, 0x8000, 0x8001, 0x000B ...


---

### **1-bit mode**

This mode works similarly, except it is treating all the input pixel values in 1-bit, same rules apply.

Evaluation only happens at the 3rd cycle of the incoming pixel values.

The binarisation follow the rule to simply make a clean cut at: **100**.

Therefore, it only works in this way:

000, 001, 010, 011, 100  -->  0

101, 110, 111            -->  1

The value mentioned above is in binary.



Following the completion of the module, I will proceed with the synthesis, and make a comparison of how much logic we need for this one compared to previous implementation.

The initial synthesis showed that this new compression unit has a cell area of about 7287 with cell count of 328.

```
============================================================
  Generated by:           Genus(TM) Synthesis Solution 21.14-s082_1
  Generated on:           Aug 24 2026  04:17:35 pm
  Module:                 Row_encode_5P
  Operating conditions:   _nominal_ (balanced_tree)
  Wireload mode:          top
  Area mode:              timing library
============================================================

   Instance   Module  Cell Count  Cell Area  Net Area   Total Area  Wireload  
------------------------------------------------------------------------------
Row_encode_5P                328   7287.034     0.000     7287.034   G5K (S)  
  (S) = wireload was automatically selected
  (T) = wireload mode is 'top'
```

By comparison, our old implementation has a cell area of 6203 with cell count of 219, which is about 17% cell area increase together with about 33% cell count increase.

```
============================================================
  Generated by:           Genus(TM) Synthesis Solution 21.14-s082_1
  Generated on:           Aug 24 2026  04:36:16 pm
  Module:                 Row_encoder_5P_plus
  Technology libraries:   fsa0a_c_generic_core_ss1p62v125c 2021Q2v1.0
                          physical_cells 
                          fsa0a_c_generic_core_ss1p62v125c 2021Q2v1.0
                          physical_cells 
  Operating conditions:   _nominal_ 
  Interconnect mode:      global
  Area mode:              physical library
============================================================

      Instance      Module  Cell Count  Cell Area  Net Area   Total Area 
-------------------------------------------------------------------------
Row_encoder_5P_plus                219   6202.728  3191.040     9393.768 

```

But this estimation is based on the physical cells, which may be more accurate.


After updating the lef info during the flow, we have the area report as below:

```
============================================================
  Generated by:           Genus(TM) Synthesis Solution 21.14-s082_1
  Generated on:           Aug 24 2026  04:45:31 pm
  Module:                 Row_encode_5P
  Operating conditions:   _nominal_ 
  Interconnect mode:      global
  Area mode:              physical library
============================================================

   Instance   Module  Cell Count  Cell Area  Net Area   Total Area 
-------------------------------------------------------------------
Row_encode_5P                287   7743.254  4382.456    12125.710 
```

Which showed a total area increase from 9393.768 to 12125.710, which roughly matches my previous estimation of about 30% area increase.

Will have to run a post-syn simulation now to verify the functionality.



## 26 Aug 2026

After repeating the simulation for this synthesised module, all the behaviour has been verified to be correct.

And then we had the meeting yesterday, which mainly was raised by research IT.

The biggest question here is:

What is the proper sequence for the following cases: 

+ Change sampling rate (tweaking N and M of course, but the whole system will be down for a moment)
+ Change the mask for a certain pixel
+ Switch between 1-bit and 3-bit mode
+ Update the sensor's threshold resistor combo
+ Overflow handling

For the quick think, these tasks can be roughly classed in 2 categories:

+ Global changes
+ Local changes
+ Chip level changes

So for tasks like: change data acquisition rate, switch between 1-bit/3-bit mode and threshold resistor combo update can be classed as global change, while changing the mask of a certain pixel and overflow handling can be treated as local changes.


## 27 Aug 2026

To make the global changes, I will have to do the following sequences:

For example, if we are switching 3-bit to 1-bit

+ Disable all the channels and log the timestamp
+ Wait until all the async FIFOs are empty, this can be finished internally inside each group
+ Start applying new settings, and log the timestamp again
+ Enable the compression and export special packet

P.S. these 2 timestamps will be available for SPI interface to read back until there is a new event.

For now we have the packets format as in:

```
[SOF][FRM_CNT][CHS][CID][PAYLOAD]....[CHS][CID][PAYLOAD][EOF]
			||
			\/
[FACE][xxxx][C0DE][0001][XXXX]....[C0DE][0003][XXXX][DEAD]
```

We shall now expand the packet format with the addition of packet type and CRC:

```
Normal science packet:

[SOF][PKT_TYP][FRM_CNT][CHS][CID][PAYLOAD]....[CHS][CID][PAYLOAD][CRC-16][EOF]

Event packet:

[SOF][PKT_TYP][FRM_CNT][TIME0<15:0>][TIME0<31:16>][3'b000,TIME0<44:32>][TIME1<15:0>][TIME1<31:16>][3'b000,TIME1<44:32>][EOF]

Overflow packet:

[SOF][PKT_TYP][FRM_CNT][TIME0<15:0>][TIME0<31:16>][3'b000,TIME0<44:32>][OVERFLOW-FIFO-ID][TIME1<15:0>][TIME1<31:16>][3'b000,TIME1<44:32>][EOF]
```


## 1 Sep 2026

I am now trying to establish the FSM for our local event handler, which should be responsible for taking care of applying configurations safely.

It should also handle the overflow situation with the following sequences:

```
FIFO overflow detected --> capture mission time T0 --> disable the compression --> wait until all fifos are empty --> reset fifo read and write --> enable compression again --> capture mission time T1 --> export event

```

However, this should be handled entirely internally.

And also there should be cases when the host wants to change the local mask, or want to change the compression operating mode.

These should be triggered by the actual command from host.

There should also be cases where we need to intentionally disable the block, for example when we adjust the system level settings like sampling rate.

So there should be few different levels of events:

+ Internal event
+ Local reconfig
+ Global reconfig
+ Safe shutdown



## 2 Sep 2026


I have now finally had a version of the event handler state machine illustration for now. Will start my RTL development.

```txt
                ┌───────────┐
                │   RESET   │
                └─────┬─────┘
                      │
       rst_n=1 && effective_enable
                      │
                      ▼
                ┌───────────┐
                │    IDLE   │
                └─────┬─────┘
                      │
        ┌─────────────┼───────────────────┐
        │             │                   │
    overflow      cmd_apply         disable request
        │             │                   │
        ▼             ▼                   ▼
   CAPTURE_T0    CAPTURE_T0        DISABLE_BLOCK
        │             │                   │
        └──────┬──────┘                   ▼
               │                   WAIT_FIFO_EMPTY
               ▼                           │
        DISABLE_BLOCK                      ▼
               │                       RESET_AFIFO
               ▼                           │
        WAIT_FIFO_EMPTY                     ▼
               │                         RESET
               ▼
          RESET_AFIFO
               │
       ┌───────┴───────────────┐
       │                       │
   overflow                local/global
       │                    configuration
       │                       │
       ▼                       ▼
 ENABLE_BLOCK          APPLY_CONFIGURATION
       │                       │
       └───────────┬───────────┘
                   ▼
              ENABLE_BLOCK
                   │
                   ▼
              CAPTURE_T1
                   │
                   ▼
              CREATE_EVENT
                   │
                   ▼
            WAIT_EVENT_ACK
                   │
                   ▼
                  IDLE
```

Now I have finished testing for this module, and now I will proceed to readapt the design for CARR_arb to have some configurability in it.

We will need to configure the maximum number of read from each fifo. 

It used to be a parameter, now we shall have it be configurable with 9-bit of parameters.


## 7 Sep 2026

I have now updated the design of CARR arbiter to make it receive the global configuration parameters.

I will now need to start the update for the packet builder to make it now able to receive event and translate that properly.

And I was testing my old design of the async fifo, had some issue with simulation, so I had a close look.

Because it has to be built on top of a real IP, key signal change needs to shift from the clock edge.

However, this key register is still getting an update at the clock edge:

```verilog
// write clock domain
always @(posedge CLK40M or negedge WRSTN) 
begin
  if(~WRSTN) begin
    write_prt_bin <= 0;
  end else begin
    // if push is asserted, increment the writing pointer
    if (PUSH && !FULL_40M) begin
      // use this line when running behavioural level simulation for afifo
      // real DPRAM IP + behavioural level external circuitry
       write_prt_bin <= #1 write_prt_bin +1;
      // 
      // use the following line when running synthesis.
      //write_prt_bin <= write_prt_bin +1;
    end
    
  end
end

```

This has caused the simulation to fail to write any data in during simulation, which has now been identified.

Now I am heading straight to make changes to packet builder.

First thing first, I will have to read through this code and organise the fsm out of it.


I have now just updated the packet builder state machine with the following addition:

 + Renamed the module to packet_builder instead of Packet_builder  
 + Added ports and states to interact with local event handler to handle special events
 + Added extra state to export META info (pkt_type)
 
So now our packet builder can generate event packets and also insert extra pkt type information into the packets.


But while testing my packet builder, I realised the hidden issue with the local event handler and this packet builder.

**When the block is enabled, newly compressed data may arrive before packet builder handles the event**

```txt
      40 Mhz        75 Mhz 
------------------------------------- 
      |          afifos_empty  
      | <-----------------| 
  reset_AFIFO ----------->| 
  apply_new_config        | 
  re-enable blk           | // EN <= 1; 
  Cap_t1                  | // event_t1 <= ???, 
  create_event            | // event_valid <= 1, enc_valid = 1, enc_data = 16'hXXXX 
  wait_eve_ack            | // event_valid = 1 --> sync to 75 Mhz,  afifo_not_empty --> sync to 75 Mhz
```

So for example at time T0, we reset the afifo:

```txt

T0 :
  reset afifo

T1:
  apply new config

T2: 
  re-enable the block              EN = 0 --> 1

T3:
  capture t1                       EN = 1, if pix_valid = 1.

T4:
  create event                     event_valid <= 1, enc_valid = 1, enc_data =  16'hXXXX

T5:
  wait_eve_ack                     event_valid = 1, afifo_not_empty = 1

```

This is not safe for the downstream logic pb to handle event before new data comes in.

So I decided to put `event_valid <= 1` in state re-enable blk and removed state create_event.

so that EN = 0 --> 1 and event_valid = 0 --> 1 will happen the same time, this for sure will be fine.

Now I will just need to build up the encapsulated block to verify this.

 
## 8 Sep 2026

Since I have now finished the design, I will now start a comprehensive simulation with local event handler, compressors, AFIFO (ideal behavioural model), arbiter and the packet builder.

But I shall also start the draft for CRC-16 module, which may be included eventually.

I have now run the testbench to give our module a test on how it would react under different situations:

The first test is the mask change, where the block mask was changed from all 1 to 00000_11111_00000_11111_00000_11111_00000_11111.

![local mask change for pixels in this block](./img/local_mask_change_from_all_1_to_alternating_1_and_0.png)

And it can be seen that the block was flagged busy and disabled right after.

Then the block was set to wait for a long time until all fifos are empty before it can be safely re-enabled.

![a very long wait before fifos are all empty, when it is finally safe](./img/block_was_disabled_and_waited_for_a_long_time_before_getting_resumed_due_to_fifo_depletion.png)

Eventually, the event packet was generated with the start timing and end timing, which is 0085 and 01BC, which is correctly saved and sampled.

![Generated event packet that contains time 0085 and 01BC and type 0001](./img/generated_event_packet_that_contains_time_information_and_type_of_event.png)

---

The second test was a global reconfiguration, which happened very quickly because the fifos are empty, so the final event packets are very short.

![the global reconfig finished quickly because the fifos are basically empty](./img/global_reconfiguration_which_takes_only_few_cycles_to_finish_and_generated_packet.png)

---

The third test was to set the frame fifo to be almost full, this resulted the packet builder to pause in state cooldown to wait until the frame fifo is normal again.

---

At last, we pushed the block to produce enough data to overflow the fifo, which should trigger the overflow handling.

It can be seen from the simulation that the first fifo to be full is fifo 4.

![The fifo 4 is getting full, which triggered the overflow contingency](./img/overflow_handling_when_fifo4_is_getting_full_this_has_caused_the_event_handler_to_start_the_mechanism.png)

This has been eventually reflected by the event packet.

![We can see that the event packet correctly recorded the event type and overflow id](./img/Overflow_event_packet_generated_from_the_event_handler_getting_pushed_out_by_the_packet_builder.png)

---

I should try to make the whole block to run on a real image next and see how well it can do.

But it seems that the new 1-bit mode really could alleviate the fifo stress. even in cases like this, it will not over flow.

The simulation is promising so far.


## 9 Sep 2026

I actually need to think what features I need to add to this very simple mission counter.

Maybe enable, soft reset?

They should be globally managed across the chip despite they are located in each block.


## 15 Sep 2026

This mission counter aside, I have generated a real image data set to be run by the data block.

We have generated some promising results with it.

For example, I put the block to a stress test with our "messy" image, rescombo of 011 and arm separation of 0.2.

I intended to push 1000 lines of pixels, and we have got the data overflow.

![Overflow on the real image data](./img/Over_flow_triggered_by_real_image_data_causing_the_EH_to_disable_the_block.png)

And it spent quite a while to drain the fifo before resuming the block.

![The actual wait is about 4 um to drain all async fifos](./img/The_long_wait_to_drain_all_fifos_before_resuming_the_compression.png)

And we received the event packet when the overflow handling was finished.

![The actual overflow event packet generated](./img/Actual_event_packet_on_overflow_simulated_over_real_image.png)


Since we have had the new packet design as in the following fashion:

```text
Normal science packet:

[SOF][PKT_TYP][FRM_CNT][CHS][CID][PAYLOAD]....[CHS][CID][PAYLOAD][CRC-16][EOF]

Event packet:

[SOF][PKT_TYP][TIME0<15:0>][TIME0<31:16>][3'b000,TIME0<44:32>][TIME1<15:0>][TIME1<31:16>][3'b000,TIME1<44:32>][EOF]

Overflow packet:

[SOF][PKT_TYP][TIME0<15:0>][TIME0<31:16>][3'b000,TIME0<44:32>][OVERFLOW-FIFO-ID][TIME1<15:0>][TIME1<31:16>][3'b000,TIME1<44:32>][EOF]
```

We do not support CRC-16 yet.

But the update to it so far, is that we do not include frame count to our science type packet.

For science type, the packet type is "SC" ==> 0x5343.

As for event type, the packet type is "EV" ==> 0x4556.

And so far, the event type are classed as:

+ overflow.         0x0000
+ local config      0x0001
+ global config     0x0002


## 18 Sep 2026

I realised some problem with my design in terms of the house keeping information.

Despite the existence of the mission counter, we do not know the exact time when the acquisition starts. 

The flow would be like:

```
acquisition starts --> global enabled --> block enabled --> compression starts
```

But we do not actually take any snapshot of the mission counter when all the blocks were enabled. And also because there is no special chip bring-up event packet. We would not have any idea when exactly the block was first enabled.

This would bring potential problem for the software to identify where we are.

---

**How would you know where you are when there is no starting line?**

---

So I decided to make some changes to the design, since what we care about this starting time is the moment when the block started acquisition. This time should be taken from the local block, and exposed to SPI to be viewed.

But to call for the start of the acquisition should be the job of our system manager, which technically should live in the clock domain of refclk.

The start of the acquisition process should be:

```
              System manager
                    │
             acquisition_start
                    │
                    ▼
              common 40 MHz
                start pulse
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
     LEH0          LEH1        LEH23
       │            │            │
    T=123456     T=123456     T=123456
```

So our block shouldn't simply just start when there is effective enable asserted and stop when there is not.

And this acquisition start time should only be sampled once when the host started this session.

But now check on the local event handler FSM, I realised this may not be achievable without ambiguity.

In the previous FSM diagram, we see that the best place to sample this ACQ_START_T would be from state `RESET` to `IDLE`. 

But this transition is very generic, it could mean both:

+ System after reset, chip bring-up from reset to acquisition
+ Block intentionally disabled, now we are turning it back on

We only want to log down the timing at the first case instead of the second.

And as for the second case, we have additional needs that also require attention.

---

**Block ACQ discontinuity length unknown**

---

We did implement the design to be able to intentionally disable the block or re-enable the block.

This can happen while all the rest of the blocks are still running and active in this session.

But this activity will not give us an exact timing of when the block was disabled/enabled.

We may be able to analyse the received data packets on the disabled block and conclude the ending time because the compression will always end the compression with the data words. So if we have not miscalculated the cycles at the receiving end, we should be able to track where we are with the last data word.

But we would not know when the block was enabled again for the similar reason as last question.

---

**Event packets fill the void when caused by events, not by others**

---

I am now very glad we had introduced the event packets so for a continuously running block, when event happens, we have the event packets to explain the "missing" data while the event handler deals with the event.

But we do not have this for intentional disable/enable block and beginning of everything.

---

**What do we need?**

---

We need extra 3 timestamps:

+ Start of the acquisition timestamp: ACQ_START_T
+ Block intentionally disabled timestamp: BLK_DISABLE_T
+ Block intentionally enabled timestamp: BLK_ENABLE_T

---

**How do we fit them into the FSM?**

---

Now here is the problem, we now need another input port: acq_start_cmd, which should be a simple pulse

And we needed extra 3 output registers that are exposed to SPI: ACQ_START_T, BLK_DISABLE_T, BLK_ENABLE_T

We need to modify the FSM state now.

In previous designs, `RESET` is the state when system after the reset, and also the resting state when block was intentionally disabled.

This seems ambiguous now if we simply use this state for both.

Therefore, I'd like to introduce a new state called `DOWN` simply as a resting state when the block was intentionally disabled.

And the system will only be at `RESET` when the system just go through reset and waiting to be brought up.


I have now updated the FSM and did some simple test on it.


## 21 Sep 2026

I was staying late on Friday 18 Sep to think about the details about the readjustment of sampling rate.

This has led to another issue: since our consuming side's frequency will be fixed at 75 Mhz, if we changed the sampling rate to lower frequencies. It will mean that the producers' side clock will be lower.

![local event handler and our consuming side of the circuitry packet builder live in two different clock domain](./img/consuming_side_fixed_at75Mhz_when_event_packets_generation_happens_at_variable_frequency.png)

Will it eventually cause the event packets racing at the packet builder's side?

**TL; DR; YES, it will at a certain point**

---

The illustration below shows the local event handler's timing when there is an event.

![timing diagram of the local event handler generating events with relations to all the signals](./img/timing_diagram_of_our_event_valid_signal_and_all_the_related_signals.png)


**Question 1 : will there be a race between the event and the compressor's afifo?**

No. Despite that event valid and block enable was asserted at the same cycle, those 2 signals have different travelling routes:


```

                 |BLK_EN --> compressor enabled --> first compressed data --> afifo not empty 
    SAMPLING X2  |                                                                  |
     FREQUENCY   |EVE_VALID                                                         |
                 |   |                                                              |
                 |   | sync                                                         |
                 |   |                                                              |
     75 Mhz      |   |====> PB received                                             |====> PB starts draining
                 |
                 |      
```


from the diagram, we could see that even in the worst case (the moment block was enabled, our pixel was valid), we would still be expecting the new compressed data in 2 cycles and then synced over to 75 Mhz so that our PB can see that the fifo is not empty.

But the event valid signal only needs to be synced to PB to be recognised.

Additionally, in PB's logic, it will prioritise event over afifo not empty, so there will not be race between event packet and new data in the fifo.

---

**Question 2 : is there a limit on how slow the sampling can go under current design scheme?**

Yes, there is.

In the timing diagram above, we can see that the new T1 will only be updated after a full cycle after the event_valid was asserted.

The timing window from T0 to T1 is $\frac{1}{2f}$, where $f$ is our sampling rate.

While checking the PB's state machine, we see that it needs the signal EVE_T1 to be stable after **5 cycles**, plus the **2 syncing cycles** for signal EVE_VALID. EVE_T1 should be ready for sampling in 7 cycles in PB's POV.

To make the event packet correctly interpreted, we need to make the following condition satisfied:

$$\frac{7}{75 \times 10^6 } > \frac{1}{2f}$$


this will give us $f > 5.357 Mhz$, which means the aircraft cannot fly slower than $107.35 ms^{-1}$

This will put a big limitation on the instruments.


**Question 3: how do we fix this?**

I intent to add extra signals in this event bus. Only one will be enough.

This new signal will be `EVE_T1_VALID`, and it needs to be synced over to PB to be recognised so it knows that out EVE_T1 is ready to consume.

And this is the last bits to be consumed in our event packet, everything else will be ready when event valid is raised. Therefore, adding only this signal will be enough.


---

Now I have all the components modified, I am ready to run some comprehensive test.

This test is modified based on the original tb_data_block, I have added some extra ports, and also fixed the event counting to make the testbench only count rising edge of the event valid.


Now the block will have to be activated by a pulse of acq_start_cmd so it will not start automatically.


I will now change the sampling rate clock to 5 Mhz, which means, clk40m now means 10 Mhz.

As expected, the packet builder will now wait for event_time1 to settle before sampling it and export the right time out.

![simulation when producer works at 10 mhz and consumer works at 75Mhz, we shall expect the PB to wait for TIME1](./img/Packet_builder_will_enter_wait_state_to_wait_event_time_t1_to_settle_under_10mhz.png)

But it seems that the right event_time1 was not sampled, the export packet still shows all 0.



okay, I just found another bug while running simulations.

From the look of it, when the data block needs to be globally reconfigured, the seemingly empty FIFO all of sudden received 1 word of data.

Which seemed odd, so I had a look into it, it appears to be the case when compressors are in wait state and then got disabled,

So the compression module needs to flush the last 2 words, timestamp and repeated word.

But it still does not match the fact that we only had 1 word read out from packet builder. 

So I had a look at one of the cases for the compression modules and afifos.

The reason why we had this is because of the local event handler, even though the compression module was trying to write 2 words into AFIFO, it was reset during last 2 words flush.

![The event handler disabled the module, but the flush state export was not captured by the event handler](./img/Compression_module_entering_flush_state_to_push_timestamp_into_AFIFO_when_disabled_but_event_handler_did_not_catch_it_and_proceed_with_reset.png)

This is because when modules disabled, the compression module needs the following flow to finish last 2 words push:

```
#### Compression ####

module      EN = 1 --> EN = 0 -->  EN = 0 
state       WAIT   --> WAIT   -->  FLUSH      --> PUSH      -->  IDLE
enc_data    ....   --> ....   -->  timestamp  --> DATA      -->   ..
enc_ready    0     -->  0     -->   1         -->   1       -->   ..
EMPTY?       1     -->  1     -->   1         -->   0
                                    Λ
#### LOCAL EVENT HANDLER ####       |

state      DSB_BLK --> WAIT_MT --> RESETAFIFO --> APL_CFG   --> EN_BLK
```

Because there is a 2 clock cycles delay, and also this "FIFOs EMPTY" signals is coming from 75 mhz clock domain. I believe the local event handler should wait longer at WAIT_FIFO_EMPTY state to make sure every last drop was squeezed into the AFIFO before resetting it.

I will extend it for another 2 clock cycles and see if this helps.

So actually, we need 5 extra cycles at least. This is because we need at least **3 cycles** for the flushing, and also another **2 cycles** for the signal all_fifo_empty to be synced back to 40 Mhz. 

And now it seems that all the last few bits of information can be properly drained.


## 23 Sep 2026

Back to this CDC design flaw, even though I have come up with the solution. It still feels a little unsafe.

Therefore, I will add an extra port for each compressor: compressor_idle.

This will simply be turned on when the block is in IDLE state.

And when the local event handler wait for the AFIFO to be empty, it needs to also check if they the compressors are in idle state.

The process will mainly be like:

```
Wait for 5 clock cycles --> check if compressor is idle && if fifos are all empty --> proceed to next state
```

## 24 Sep 2026

I am now organising the registers we may need for a local block and global system, so that we could arrange the space for the needed registers.

This will be found in the excel sheet. 



## 21 Oct 2026

Previously on Messiah....

I have been trying to migrating my work form allman now to Gilmour where tools are much more recent and the machine is snappier.

The whole flow has been verified....

That includes the simulation, synthesis and physical layout design.

---

Now back to my main quest, I have now made some debugging using the LLM to give me some potential bugs I may have overlooked. 

Now I am fixing them.

They are classed in 4 levels:

+ Level 1: Functional bugs
+ Level 2: Margins and CDC hygiene
+ Level 3: Features
+ Level 4: cleanup

Now I am starting with Level 1 which may lead to silicon risk

---

**Async FIFO's FULL_REG was reset by RRSTN instead of WRSTN**

This is a very important bug to be fixed, and this has now been fixed in Gilmour.


---

**local_event_handler, we need to register afifo_reset_n**

afifo_reset_n is combinational output, to make it safe, we need to register it so modules and fifos will not get accidentally reset.

---

## 27 Oct 2026

I have now finished some minor linting for the RTL code to make the design more robust. 

Will now push further for the downstream logic design.

Now I am making the Async FIFO a true pre-fetch FIFO with the capability for back-to-back pop.

Because current design does this:

```
cycle             0        1       2       3       4       5
pop               0        1       1       1       0       0
rd_prt_bin        0        0       1       2       3       3
DOB             D[0]      D[0]    D[0]    D[1]    D[2]    D[3]
```

It works now because we only pop FIFO every other cycle:

```
cycle             0        1       2       3       4       5       6
pop               0        1       0       1       0       1       0
rd_prt_bin        0        0       1       1       2       2       3
DOB             D[0]      D[0]    D[0]    D[1]    D[1]    D[2]     D[2]
                                   ^               ^                ^
```

We can see that the RAM IP will have to wait for one cycle to register the address and point it to `DOB`

Therefore, the only safe way to read the right data is to wait the next cycle, which is not a true pre-fetch FIFO.

what we want is:

```
cycle             0        1       2       3       4       5
pop               0        1       1       1       0       0
rd_prt_bin        0        1       2       3       3       3
DOB             D[0]      D[0]    D[1]    D[2]    D[3]    D[3]
```
so for the actual read address, we will do the following:

```verilog
assign [8:0] rd_addr = rd_prt_bin + POP_OK;
```

## 30 Oct 2026

Now I have finished the synthesis, and I managed to run the data block gate level simulation with timing back annotation.

But it seems that there seems to be a problem during simulation.

It can be seen from the simulation that the data to be pushed into the frame fifo is XXXX.

This is due to that fact that we have unknown input for selected ID from async FIFO.

One step before this is because the empty75m flag was failing on channel 0, which leads to the arbiter's next choice logic to fail when there is unknown empty state from async fifo.

What was causing this is because of the synchronisation between clock domain.

Since we have the flag defined as:

```verilog
assign EMPTY_75M = (read_prt_gray == write_prt_gray_sync_2);
```

and both `read_prt_gray` and `write_prt_gray_sync_2` are fully registered in 75 Mhz, so this assignment is safe.

But in the simulation, what happened was `write_prt_gray` updated right near the edge of 75 Mhz, which has caused one bit of it to not be passed properly to `write_prt_gray_sync_1`, which then propagated to the next flop for synchronisation.

So to explain it:

```
write_prt_gray (at 40 Mhz) updated near the edge of 75 Mhz
                    |
                    V
write_prt_gray_sync_1/2 propagated unknown state X
                    |
                    V
async fifo 0 EMPTY_75M failed when write_prt_gray_sync_2 has unknown state
                    |
                    V
Arbiter failed to make a decision to choose which fifo to pop next
                    |
                    V
next selected channel's ID unknown (SEL_FIFO_IDQ unknown)
                    |
                    V
Packet builder failed to produce the next frame word
```

Since this is more of a simulation problem rather than a structural problem with the design, we simply just need to turn off the timing checks for those specific synchronising flops.

This can be done with a tfile, in the tfile, we simply list the actual registers in the synthesised netlist.

an example tfile 

```
// sync_first_stage.tfile
PATH tb_data_block.dut.\encoder_fifo_blk[0].i_Async_FIFO_256X16 .\write_prt_gray_sync_1_reg[0]  -tcheck
...
```

and during simulation, we simply add this file as an additional option like this:

```
xrun -sv +access+rwc -gui -timescale 1ns/1ps \
     -tfile exclude.tfile \
     tb_data_block.sv \
     ../syn/outputs_from_syn/data_block_syn.v \
     <fsa0a_c_generic_core cell Verilog model> \
     <SJ180_256X16X1CM4 Verilog model>
```
But to note that we need to add the back slash `\` for certain instances because their naming contains certain characters that are not allowed in normal verilog syntax

as for `encoder_fifo_blk[0]`, since it contains the special character `[]`, it has to be escaped with a leading back slash. And to finish the escaping, we need an intentional white space after the reference naming, that explains the white space after `i_Async_FIFO_256X16`.

After having this tfile included, we managed to have the simulation running properly, and it produces the right behaviour I was looking for.

But because I did not expose some ports to the interface, they have been optimised and not connected.

Therefore, I need to revise my code to clearly expose ports to certain part of the design.

As for data block, it contains:
+ Row encoder
+ Async fifo
+ CARR arbiter
+ Packet builder
+ Local event handler

So we need to expose the ports to interface ADCs, local register bank, global system manager and down stream logic.

But the flow now seems to be working, and I can try to proceed for layout design next.

## 04 Nov 2026

I have been trying to do some simple layout design with innovus, but the problem is that this design is a little incomplete since I have not included the local register bank module.

And because of this, the internal registers that was supposed to be read back from the register bank was trimmed by synthesis tool genus.

The current layout looks like this:

![current proposed sandwich design for data block](./img/current_proposed_layout_of_the_design_in_innovus.png)

```
                top edge: ADC outputs in order 0 1 2 3 4 5 6 7
 ┌───────────────────────────── ≤ 1500 µm ──────────────────────────────┐
 │  enc0   ┊   enc2   ┊   enc4   ┊   enc6   ┊        band A             │
 │ ┌─W──┐  ┊ ┌─W──┐   ┊ ┌─W──┐   ┊ ┌─W──┐   ┊                           │
 │ │ S0 │ 1┊ │ S2 │ 3 ┊ │ S4 │ 5 ┊ │ S6 │ 7 ┊   R0                      │
 │ └─R──┘  ┊ └─R──┘   ┊ └─R──┘   ┊ └─R──┘   ┊                           │
 │  read sides · arbiter · packet builder · handler · mission counter   │ band B
 │ ┌─R──┐  ┊ ┌─R──┐   ┊ ┌─R──┐   ┊ ┌─R──┐   ┊                           │
 │ │ S1 │  ┊ │ S3 │   ┊ │ S5 │   ┊ │ S7 │   ┊   MX                      │
 │ └─W──┘  ┊ └─W──┘   ┊ └─W──┘   ┊ └─W──┘   ┊                           │
 │  enc1   ┊   enc3   ┊   enc5   ┊   enc7   ┊        band C             │
 └──────────────────────────────────────────────────────────────────────┘
   ┊ = 30–35 µm gap carrying the odd channel's ADC wires straight down
   ```


The data from ADC will come from above and travel to its individual encoder and fifo, where even numbered channel will have shorter distance while the odd numbered channel needs to travel longer to reach the other end.

And the reading logic, packet builder and event handler ans tuff will lie in the middle. 

This is due to the narrow width we are constrained to because of pixel width.

Another thing that I learnt that was handy was to create a relative floor plan when placing the IP blocks where we can set one block as a reference block, and the other one as target block.

As for the edges, the tool by default count from 0 to max number clock-wise, and it start from left side.

```
                   1
        ┌─────────────────────┐
        |                     |
        |                     |
        |                     |
        |                     |
      0 |                     | 2
        |                     |
        |                     |
        |                     |
        |                     |
        └─────────────────────┘
                   3
```

So in this example, if we set the horizontal edge separate where we make both reference edge and object edge at 1, and offset as 0, they will be aligned by top edge.

similarly, if we set the reference edge as 2, and object edge as 0, offset as 70, they will be separated by 70 um.

And then when we simply move the reference object, the target object will move accordingly.

![relative floorplan design technique](./img/relative_floorplan_design_for_the_IP_blocks_during_floorplan_designing.png)

This could come in really handy. 

But This layout design would bring extra long wires from ADC to the encoder for odd channels, I specifically left space between async fifos, so the wiring can cross the "channel", but still it felt not ideal.


So I would probably wish to reorganise the design to keep some hierarchy like:

```
                data_block
                    |
                    |
        -------------------------------------
        |           |                       |
duo_channel*4     local_event_handler    packet_builder/CARR_arbiter
        |
    --------------
    |            |
row_encoder*2   Async_fifo*2
```


instead of a flattened design, I could simply run the hierarchical implementation 4 times for duo_channel.

And also I would like to merge packet builder and arbiter, not sure if that will help with the layout design.

But the arrangement now is definitely a little too scattered.

In the meantime, I will need to optimise and update the local register bank design.

It has also been pointed out to me by claude that I do have an extra long combinational path between packet builder and Async fifo

```
Packet builder              CARR_arbiter                 Async fifo

curr_state                   purely comb
  |
  └─> do_pop_slot --------> sel_idx_d/pop   ------------> read_prt_bin update
```

But when I do the timing check itself, I found that this paths does not exist in the top 10 worst slack, therefore I would like to go ahead and see how this reorganisation would work.

I will just have to reorganise it first and then analyse the timing after synthesis.


## 05 Nov 2026

Before that I will develop the local register bank module, which should run at refclk, which should be 20 Mhz.



## 24 Nov 2026

Returned from holiday, will now drafting the local register bank manager following my last chip 4 design.

It should run on 2 different clock domains, the refclk domain and the clk40m domain.

About the commands that can be generated from this module

```
                         local bank (refclk)                                    clk40m
  AHB-lite ──► decode ──► local cmd reg ─┐
                                         ├─OR─► acq_start_req ──► cmd_toggle_cdc ──► cmd_acq_start
 glb_acq_start ──────────────────────────┘

  AHB-lite ──► local cmd reg ─┐
                              ├─OR─► chn_rst_req ─(idle?)─► cmd_toggle_cdc ──► soft-reset generator
 glb_chn_reset ───────────────┘

 AHB-lite ──► local cmd reg ──────────► apply_mask_req ───► cmd_toggle_cdc ──► cmd_apply_mask

 glb_reconfig ────────────────────────► reconfig_req ─────► cmd_toggle_cdc ──► global_reconfig

 blk_enable reg ─┐
                 ├─AND─► blk_en_ref ──► 2-FF sync ─────────────────────────────► eff_enable
 glb_enable ─────┘

 glb_mode, glb_nmax ═══════════════ quasi-static, passed straight through ═════► mode, NMAX
 ```

From the flow, I will implement both a global level and register level of commands for both image acquisition start and channel reset.

Both the global level and bank register level of command live in the refclk clock domain, so it should not be a problem when they get OR-ed or AND-ed at the reg bank module.

Another thing I would need to think about is the assignment for the registers, how many bits do we need for the address and how many bits do we need for the data?

I would probably end up using 16-bit address and 16-bit data but a lot of design will have to use a place holder for it for now.



## 25 Nov 2026

Working on the structure and coding.....

And the overall strucutre is like this for addressing:

```
 15    14 ........ 10   9 ...... 6   5 ........ 0
[R/W] [  bank ID (5)  ] [reserved ] [ register (6) ]
```

We are now using 16-bit address for the SPI addressing instead of 8 due to number of components in our design to select.

And within each register bank, we have the following structure for our first design.

```
// ---------------------------------------------------------------------------
// Register map (refclk), 0x00-0x3F
// 0x00       SCRATCH                                                   R/W
// 0x01       CTRL      [0] local_en [1] link_up                        R/W
// 0x02       CMD       [0] apply_mask [1] chn_rst [2] acq_start        W (reads 0)
// 0x03       STATUS    [0] blk_enabled [1] blk_busy [2] mask_busy
//                      [3] rst_busy [4] acq_busy [5] mask_pend
//                      [6] reconf_pend [7] cfg_busy                     R
// 0x04       STICKY    [0] any_rej [1] mask_rej [2] rst_rej [3] acq_rej
//                      [4] cfg_rej [5] mask_wr_rej  [15:8] fifo_ovf     R/W1C
// 0x05-0x07  MASK_SHADOW 16/16/8 (writes ignored while mask is in use) R/W
// 0x0C-0x0E  ACQ_START_T   16/16/13                                    R
// 0x0F-0x11  BLK_DISABLE_T 16/16/13                                    R
// 0x12-0x14  BLK_ENABLE_T  16/16/13                                    R
// ---------------------------------------------------------------------------
```

This would call for some update to the local event handler.
1. reconf_pend and mask_pend from local event hanlder should be exposed to local register bank
2. possibly I need to expose the fifo overflow status out to the sticky flag too, but so far, I have not included fifo_ovf in current version
3. maybe local event handler's FSM state to STATUS?

## 26 Nov 2026

The first version is finally up, also got this checked by claude.

There seem to be only very few bugs (wires not connected, bits width not matching, reset polarity wrong etc.)

And it fixed all of them and decided to make the reg bank to read directly from the local event handler for the mission time snapshots.

Its reasoning is sound, what we are reading is a quasi-static bus, so we can directly read them when the conditions are met, and this should be taken care of in software.

```
   NAME             READING CONDITION

ACQ_START_T           BLK_ENABLED 
BLK_DISABLE_T         !BLK_ENABLED & !BLK_BUSY
BLK_ENABLE_T          !BLK_ENABLED & !BLK_BUSY
```

And it is recommended to read these stamps twice and make sure they are consistent.

I will now run the simulation myself to check the waveform, but it should be okay.


## 27 Nov 2026

I have observed the simulation waveform carefully, and it seems the simulation showed correct behaviour as expected.

What happens next will be the update to the local event handler to expose the necessary ports to the register bank.

## 30 Nov 2026

There are still some slots left unfilled intentionally, because I have not made up my mind about them.

But it will be nice to include in the future.

They are:

```
0x08-0x0A           MASK_ACTIVE                 40 bits                                     R           read when not busy
0x0B                CFG_ACTIVE                  [0] mode_1bit [10:1] NMAX [15:11] epoch     R           ..
```

So the planned system manager will follow similar idea as the local event handler where the settings and configurations will be saved in the register banks, and actual execution and setting update will be carried out by the system manager:

```
host (SPI) ──► bank 29: PLL / LVDS settings (requested values, shadow)  ─┐
host (SPI) ──► bank 28: system manager control / status ─────────────────┼──► system manager FSM ──► PLL, LVDS, reset release,
                                                                         │                           clock gating, glb_enable gating
host (SPI) ──► bank 30: global control ──────────────────────────────────┘
```

And I will have the banks managed as below:

```
Final map

Bank                Purpose
0–23                local channel banks
24–26               reserved
27                  broadcast write to all local banks (optional)
28                  system manager: control, status, errors, lane summary
29                  PLL / LVDS settings (requested values, applied by the manager)
30                  global control: glb_enable request, glb_reconfig, glb_acq_start, glb_sfw_reset, NMAX, mode
31                  chip info: chip ID, version, scratch, number of lanes, feature bits
```


Also another detail with the clock gating:

We should have the following structure for the clock gating:

![The physical gate level architecture for the clock gating](./img/Sync_and_clock_gating_physical_architecture_with_gates.png)

This is because the gating signal needs to be synchronised to target clock domain.

However, if we implement this simply with 2 flops, this may still create some glitch with the gated clock:

![We may produce glitchy clock waveform with this solution despite the synchronised gate signal](./img/Sync_and_clock_gating_solution_given_the_waveform_we_might_produce_glitchy_clock.png)

So for this specific task, we should use the provided gating cells, in our case, we could use **GCKESN/P/T/F**

so we may need to manually instantiate and lay them out.

They should have the port as below:

```
E TE CK Q 
```

And they should be used as below:

```verilog

wire  gate_signal;
reg gate_meta, gate_sync;
wire gated_clock;


always @(posedge target_clk or posedge rstn) begin
    if (!rstn) begin
        // reset
        gate_meta <= 0;
        gate_sync <=  0;
    end
    else begin
        gate_meta <= gate_signal;
        gate_sync <=  gate_meta;
    end
end


GCKESN ICG_clkgate (.E(gate_sync), .TE(1'b0), .CK(target_clk), .Q(gated_clock));

```


## 1 Dec 2026

After some discussing, based on the whole system architecture, we now have a chip bring-up sequence:

1. Powers and clocks
    - Supply currents are as expected with the chip held in reset. Record them as your reference.
    - refclk is present and at the right frequency
2. Reset release and SPI

    - Release the chip reset. refclk logic, the SPI interface and the system manager come out of reset; with auto_boot off, nothing else starts.
    - Read chip ID and version from bank 31. This proves SPI framing, the read turnaround and the read multiplexer.
    - Write and read back the scratch register in every bank, using a different value per bank (for example 0x5A00 + bank number). This proves the decoder and catches stuck or swapped address bits.
    - Try a broadcast write to one local register and confirm that all 24 banks see it.

3. Fixed PLL (300 MHz)

    - Start the fixed PLL through the system manager. Since the PLL has no lock signal, wait the settle time, then read its frequency counter (FREQ_CNT) and check it against the expected value.
    - Check the divided clock output pin on a scope at the same time. It's independent of the counter, so it cross-checks it.

4. 75 MHz domain and LVDS

    - Release the 75 MHz resets: packet builders, frame FIFOs, link FSMs.
    - Enable the LVDS drivers. Check the supply current change and the output swing on a scope.
    - The link FSMs send their training pattern, including each lane's ID.

5. Link alignment on the Zynq

    - Align each lane: bit alignment, then word alignment.
    - Confirm each lane's ID matches its expected position. This catches PCB lane swaps.
    - Run a PRBS bit-error-rate test on every lane, using the PRBS generator before the serialiser, for long enough to trust the link (minutes, not milliseconds).
    - Set link_up for each aligned lane.

6. Configurable PLL (sample clock)

    - Program the dividers for the desired sample rate in bank 29, and have the manager start the PLL.
    - Check its frequency counter; then the manager ungates clk40m.
    - Release the 40 MHz resets: encoders, local event handlers, the 40 MHz side of the register banks.

7. Configuration

    - Write NMAX and mode in bank 30, and masks in each local bank. Issue glb_reconfig and apply-mask.
    - Read back the applied values (mask and configuration read-back), and check that cmd_busy and the pending flags clear and no rejection flags are set.

8. Known-pattern data path

    - On the one group with the fixed or counting test pattern, enable that block and start acquisition.
    - Decode it on the Zynq and compare with the expected pattern word for word. This verifies the encoder, async FIFO, arbiter, packet builder, frame FIFO and link with data you can predict.
    - Check the frame counter advances with no gaps, and that the event packets for enable and start appear, with correct timestamps.

9. Real pixels, then stress

    - Enable all lanes, start acquisition (global), and check that every lane delivers frames and the timestamps agree across lanes.
    - Stress test: incompressible data or a high sample rate, to force overflows. Confirm each lane recovers by itself (event packets show the pause and resume, the sticky overflow flags set) and the link never drops.
    - Recovery paths:
        + disable and re-enable one lane;
        + channel reset;
        + a rate change through the configurable PLL;
        + retrain one link while the others keep running.


And for the sampling rate change, we would have the following sequences:

1. Disable all lanes with the global enable (glb_enable low from the system manager), not 24 separate local writes.
2. Wait until all 24 lanes are idle, using a timeout:
    - blk_enabled = 0 and blk_busy = 0 for every lane (one read of LANE_SUMMARY);
    - no command in flight (cmd_busy clear in each bank). A command left in flight while clk40m is stopped just waits, but starting from a quiet state is simpler to reason about.
3. If the timeout expires, stop with a drain-timeout error. A lane that can't drain usually has a link problem, and changing the PLL won't fix it.
4. Gate clk40m. The gate's enable must be synchronised to the clock it gates, and that synchroniser must be clocked by the ungated PLL output, so it keeps running while the gated clock is stopped. A clock-gating cell holds its enable in a latch clocked by that same clock; an enable arriving from refclk at an arbitrary moment could make that latch go metastable and glitch the clock.
5. Disable the PLL, apply the new ratio, wait for it to settle. Since clk40m is already gated, whatever the PLL produces while it's changing never reaches the logic.
6. Frequency check. Count the ungated PLL output against refclk over several windows, and require them all to be in range. If it fails, retry a set number of times, then stop with pll_cfg_ok = 0 and an error, leaving the clock gated.
7. Ungate clk40m (the step that was missing), then wait a few clk40m cycles.
8. Re-enable the lanes with glb_enable high. Each handler goes from DOWN back to IDLE and resumes. Each lane records BLK_ENABLE_T and sends its enable event, so the stream shows the pause around the rate change.
9. Back to normal. Increment the configuration epoch, and record the new rate code where the host can read it.

## 2 Dec 2026

**❗️PROBLEM: CHUNKY BROADCASTING BUSES AND READBACK BUSES**

Since we will be having 24 blocks of channels, and each one operates around the AHB-lite like bus. I have been wondering how this would be actually laid out with our space given.

If we do actually stick to the old solution, we should broadcast the following bus:

+ HADDR\[5:0\]
+ HWDATA\[15:0\]
+ HSEL\[23:0\]
+ HWRITE

In total, 47 lines

This would bring extra 24-bit hsel signal globally, which would only save 10-bit address line, which means we are adding extra 14-bit lines for global wiring.

Additionally, when we read back from each bank, traditionally we shall mux these HRDATA back into one module and select one out of 24.

So HRDATA\[15:0\] \[23:0\] will leave us at least 384 lines of data, if we actually do this, it will be huge and stupid.

**SOLUTION 1: LOCALISE DECODING**

So the trick to this would be: we still broadcast the actual 16-bit address, decoding should be finished locally inside the bank.

This would mean that we would broadcast the following buses:

+ HADDR\[15:0\]
+ HWDATA\[15:0\]

In total, 32 lines.

Since decoding only happens inside the register bank, we need to leave the bank with a bank ID input:

```verilog

input   [4:0]   bank_id;

wire HWRITE = HADDR [15];
wire HSEL = (HADDR[14:10] == bank_id) | (HADDR[14:10] == 5'd27 && HWRITE); // module will be selected if current bank is selected or we are broadcasting and writing
```

This will localise the decoding process into each bank, while the master simply just broadcast the same address and data across all the banks.

When the packet is meant for a specific bank, the bank will turn on the HSEL itself. 

![AHB bus data tap combined with localised address decoding](./img/write_data_tap_and_localised_address_decoding.png)

This will allow us to design the module once and duplicate it across the chip, the only catch is that we need to manually tie the `bank_id` for each bank.

Notice also how this solution would still allow us to broadcast the same data to the same slot within each bank.


**SOLUTION 2: DAISY CHAIN THE DATA READ**

So instead of having them all back to one mux, we shall OR all the HRDATA from each bank back to the system manager.

![a simple illustration of HRDATA daisy chain](./img/simple_illustration_of_the_readback_data_daisy_chain.png)

This would work because when the bank is not read, it will simply spit out 16'h0000, which can be OR-ed back out if there is any other bank that would answer this read request.

The biggest challenge here would be that the data will have to potentially cross the whole chip back to the AHB master in 1 refclk cycle, that is 50 ns.

It may sound a little concerning, but should be doable.

Another challenge would be with the layout design where we would need to include a feed through with each block, which shouldn't be difficult to do.


Okay, I had a quick touch up on the local event handler, and now it has pulled out the mask_pend signal and reconf_pend signal out to the channel register bank, so it can be logged and registered.


## 3 Dec 2026

After some planning with the whole chip layout, we realised the area left for the digital component is very limited.

Especially if we need to include the master control, we may need to reduce the number of pixels, AGAIN to make it fit.

![The chip layout design with just 5mm by 10mm trying to make every thing fit](./img/layout_of_the_intended_chip_design_with_5_by_20.png)

So it appears that for each digital component, we may only be able to have $1600 \miu m \times 1000 \miu m$ for it.

So if we make the area a polygon then we could probably have more area like below:

```
                        1600
        ------------------------------------
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                                  |   1000
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                                  |
        |                 ------------------
        |                 |      800
        |                 |
        |                 | 400
        |                 |
        |                 |
        ------------------ 
                800                            
```


I should now speed up the design for the downstream logic, which is now just the frame fifo, link manager and word to bytes tool box.


## 7 Dec 2026

I will now review the code from last implementation for our packet fifo link to see if there is any modifications needed.

The code has now been revised, the link controller can now be retrained if there is reconnection needed.

But the process goes as:

1. signal link_up goes low
2. controller switch back to training mode and keep on draining frame fifo (we are ditching all the data)
3. host issues link_up again to resume the transmission when LVDS training is done

It has also been pointed out to me that because I have the local register bank address 0x01 designed as

```
CTRL                [0] blk enable  [1] link up



assign local_blk_enable = CTRL[0] & CTRL[1];
```

So when the link is lost, host issues SPI write to change CTRL\[1\] to 0, this would actually disable the local block directly.

And it would be recommended to connect CTRL\[1\] to our link controller instead of giving a hardware level link up.


## 8 Dec 2026

I am now reviewing the simulation waveform for the link layer logic.

From the look of it, the behaviour of the link controller has been fine, but I suppose we should expose the fifo status of the frame fifo.

It occurred to me when I see the link controller is trying to drain the frame fifo while retrain the link.

Would there be a case when the frame fifo is not entirely drained while link is trained and up again?

Maybe...

Therefore, we should add some minimum link training time so that when we are re-syncing, we could make sure it can drain the frame fifo completely.

This would be at least 1024 cycles or give it a margin of 26 cycles say 1050 cycles, that is **14 us**.

Another solution would be to add the FIFO status readable from the channel register bank and read the FIFO status before issuing the link up status.


I will start running the synthesis now for the PKT_FIFO_LINK.


## 9 Dec 2026

I have now finished the synthesis of this encapsulation of the packet frame fifo and link controller.

I have also run a gate-level simulation to check if it still works with timing annotation.

From what I can observe, the gate level simulation works out okay.

The synthesis reported that the total area is **149183** with a total cell count of **229**.

Coming up next, I will re-run the simulation of the data block where I shall include the channel register bank.

In the meantime, I will also update the AHB-bus for each bank so that they are scalable and ready to be integrated.


## 10 Dec 2026

I have debugged and finished the main code for a single channel where it is called

It consists of the following blocks:

+ data block
+ channel register bank
+ packet fifo link, the down stream logic

This block has also been modified to fit the scalable design and local decoding.

I have also ran the synthesis for the block.

And it appears that the estimate for the block would be **1,166,050**, by comparison, the reserved area counts up to **1,920,000**.

So theoretically it should fit, but technically, it may not.

I will try to do the place and route floor planning with it.



## 14 Dec 2026

Now that I have done a preliminary synthesis, I could probably run a quick gate level simulation and see the behaviour before putting it to place and route.

**BUT, THIS IS NOT THE FINAL VERSION OF RTL**

The module itself is okay, but, there is still a lot more to do, for example, the FIFO status registers and also I forgot to add the 2FF synchroniser for GLB_ENABLE to 40mhz local event handler.


and clearly in genus, if you load a database save from before, all the setup variables will not be available for you to use unless you set it up again.


Now that I have set up the dont touch, the estimated area of the whole block is **1166372.518**, slightly bigger than **1,166,050**.


I have now just imported the design and tried a quick floorplanning, and it seems the design might just fit.

![The quick layout floorplan without routing shows the possibility of the design](./img/quick_layout_of_a_single_bank_tile_that_is_meant_to_be_duplicated.png)


## 17 Dec 2026

For the last couple of days, I have been trying to do some place and route for the single tile and made the hierarchical implementation.

I have finished the channel register bank and the link side, now I will head to the data block.

From the cell utilisation density, it seems the design will fit.

But we just have to be careful with the placement and timing.

There are a lot of metal 5, metal 6 routing across the memory IP, which is allowed, just not pretty. But to make everything fit and make routing possible, this is something we have to do.

The most dense design is the data block, and the routing has been a little challenging, but it seems that there will be not much congestion if I allow the routing metal from 2 to 6. There will be some problem if I only allow the routing from 2 to 5 though.

I have also finished the data block design, now I am trying to run a top routing, but because of the way the pins have been automatically assigned, the routing now needs to go over the committed partition. This has caused some routing errors.

![The top level partition that did not end well due to some unreasonable pin assignments](./img/top_level_of_partition_that_did_not_end_well.png)

I will see if we could fix this on the top reassembling. 

From the timing report, it seems from the top level, there will be no setup or hold violations.

And this is the final layout I got while putting them all together:

![Final layout of the whole single tile design](./img/The_final_layout_of_the_whole_single_tile_partition_and_it_looks_there_is_still_room_to_optimise.png)


**There are some issues I observed:**


1. While I initially placed the design, there are some cells got pushed out of the design guide of the downstream logic PKT_FIFO_LINK, and it has caused the output pins BYTE to be routed in a weird way.

![The squeezed out cells outside the design guide](./img/squeezed_out_cells_from_outside_the_design_guide_of_PKT_FIFO_LINK.png)

With a quick look, it can be confirmed it is a buffer cell, the reason why it is here it likely due to a load or output delay requirement from the SDC constraint. 

This explains why the cell has the input from inside the design guide, and eventually connected to the output port.

2. The cells needed for channel register bank and pkt fifo link are particularly small, so essentially, they can be allocated with less pace for place and route.

3. The pin assignment with the individual partition may not fully agree with RTL using hierarchical approach, it is therefore best to check the pins assigned before committing the partition.

4. Channel register bank will need more space for routing, leave more space for it between this reg bank and data block.

