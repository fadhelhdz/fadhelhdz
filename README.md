# Fadhel

I work on FPGA engineering, AI applications, and research in quantum networking and semantic communication.

## FPGA engineering

**[dnn-accelerator](https://github.com/fadhelhdz/dnn-accelerator)**: a 3×3 systolic array prototype in Verilog, built from 16-bit fixed-point multiply-accumulate units and simulated with a stimulus testbench.\
Source: [array](https://github.com/fadhelhdz/dnn-accelerator/blob/b733163dc25b0f9137db9834a8fa5c3cb5dcff04/DNN_accelerator.srcs/sources_1/new/systolic_array_DNN.v) · [MAC unit](https://github.com/fadhelhdz/dnn-accelerator/blob/b733163dc25b0f9137db9834a8fa5c3cb5dcff04/DNN_accelerator.srcs/sources_1/new/mac_unit.v)

**[llm-acc](https://github.com/fadhelhdz/llm-acc)**: a Vitis HLS component that streams signed 8-bit rotary positional encoding coefficients over AXI4-Stream. The self-checking testbench matched all 65,024 coefficients in C simulation and passed RTL co-simulation.\
Source: [HLS implementation](https://github.com/fadhelhdz/llm-acc/blob/438a72148bb5f1f6a424a8ce333b603b172ea346/rotary_encoding/rotary_encoding.cpp) · [testbench](https://github.com/fadhelhdz/llm-acc/blob/438a72148bb5f1f6a424a8ce333b603b172ea346/rotary_encoding/tb_rotary_encoding.cpp)

## AI applications

**[hris-ai-demo](https://github.com/fadhelhdz/hris-ai-demo)**: an HR management demo in Flask and React where Gemini turns Indonesian or English requests into SQL. Generated SQL runs under an allow-list, and edits are previewed and confirmed before saving. It also runs offline with scripted requests and synthetic data.\
Source: [SQL guard](https://github.com/fadhelhdz/hris-ai-demo/blob/7f60af18af1a612e2e2d112e640120ce8d7e2e9d/backend/hris/sql_guard.py) · [model evaluation](https://github.com/fadhelhdz/hris-ai-demo/blob/7f60af18af1a612e2e2d112e640120ce8d7e2e9d/backend/evaluate_gemini.py)

**[condo-gpt-demo](https://github.com/fadhelhdz/condo-gpt-demo)**: a Flask chat app where a LangGraph agent answers condo sales questions through SQL tools. The verified offline demo uses a synthetic SQLite database and scripted model responses; live services are untested.\
Source: [agent](https://github.com/fadhelhdz/condo-gpt-demo/blob/b7fbd36b3cea65da73d5947ec78edfde9f1e5fba/main.py) · [output validation](https://github.com/fadhelhdz/condo-gpt-demo/blob/b7fbd36b3cea65da73d5947ec78edfde9f1e5fba/rendering.py)

## Research

**[quantum-anonymous-dialogue](https://github.com/fadhelhdz/quantum-anonymous-dialogue)**: NetSquid simulations of anonymous GHZ preparation and bidirectional teleportation under depolarizing, dephasing and bit-flip noise. The repository includes numerical validation checks for the GHZ and anonymous-state fidelities; the message fidelities under noise are simulation estimates without a numerical reference.\
Source: [quantum operations](https://github.com/fadhelhdz/quantum-anonymous-dialogue/blob/2bae5e25d37457345e750398ef8cfe8b6a6b29a0/quantum_tools/quantum_operations.py) · [numerical checks](https://github.com/fadhelhdz/quantum-anonymous-dialogue/blob/2bae5e25d37457345e750398ef8cfe8b6a6b29a0/check_results.py)

**[semantic-diffusion](https://github.com/fadhelhdz/semantic-diffusion)**: PyTorch image transmission over a simulated noisy channel, accompanying the co-authored paper [*Edge Diffusion Block*](https://github.com/fadhelhdz/semantic-diffusion/blob/d1c12092d8b6e881f3f717ba59e85c122ccfe7ba/Project_Edge_Diffusion_Block_SC.pdf). I implemented the joint source–channel coding (JSCC) model, channel simulation, diffusion post-processing and evaluation.\
Source: [JSCC model](https://github.com/fadhelhdz/semantic-diffusion/blob/d1c12092d8b6e881f3f717ba59e85c122ccfe7ba/codes/channel/proposed_model.py) · [evaluation](https://github.com/fadhelhdz/semantic-diffusion/blob/d1c12092d8b6e881f3f717ba59e85c122ccfe7ba/scripts/smoke_eval.py)
