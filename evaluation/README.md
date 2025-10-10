For hle,

1. Export what you need

```
export JUDGE_MODEL=Your model name
export JUDGE_MODEL_API_KEY=Your api key
export JUDGE_MODEL_API_BASE=Your base url
```

2. Run this command

```
python eval_hle_official.py --input_fp <your_model_prediction_jsonl_file> --tokenizer_path ./Tongyi-DeepResearch-30B-A3B
```


For other benchmarks (outdated, may not work),

1. Export what you need
```
export OPENAI_API_KEY=Your openai api key
export OPENAI_API_BASE=Your openai api base
export API_KEY=Your api key
export BASE_URL=Your base url
export Qwen2_5_7B_PATH=Your qwen model path
```

2. Run this command

```
python evaluate_all_official.py --input_fp your_input_folder --dataset your_evaluated_dataset 


