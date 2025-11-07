# 1) Deploy the knowledge base stack
aws cloudformation deploy \
  --stack-name finai-kb \
  --template-file 01-kb.yaml \
  --capabilities CAPABILITY_NAMED_IAM

# Grab the KB ID
KB_ID=$(aws cloudformation describe-stacks --stack-name finai-kb \
  --query "Stacks[0].Outputs[?OutputKey=='OutKBId'].OutputValue" --output text)

# 2) Deploy the app + guardrail + API
aws cloudformation deploy \
  --stack-name finai-app \
  --template-file 02-app.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides KnowledgeBaseId=$KB_ID

# 3) Upload "Regs" directory to regs s3 bucket

# Test
API_URL=$(aws cloudformation describe-stacks --stack-name finai-app \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" --output text)

curl -sX POST "$API_URL" -H "content-type: application/json" -d @- <<'JSON'
{"memo":"Our balanced fund targets steady growth. Past performance is not indicative of future results."}
JSON