# AI活用よりDocDDベースのコード生成
<!-- PROFILE_BADGE_START -->

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?logo=github)](https://github.com/8alfalfa8)
[![Qiita](https://img.shields.io/badge/Qiita-Profile-55C500?logo=qiita&logoColor=white)](https://qiita.com/8alfalfa8)
[![Zenn](https://img.shields.io/badge/Zenn-Profile-3EA8FF?logo=zenn&logoColor=white)](https://zenn.dev/8alfalfa8)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/8alfalfa8)

<!-- PROFILE_BADGE_END -->


## 1. AI利用の全体像

```mermaid
graph TB
    subgraph "インプット（ドキュメント）"
        A1[要件定義書<br/>IRD/*.md]
        A2[設計書<br/>architecture/*.md]
        A3[API仕様<br/>openapi/*.yaml]
        A4[ADR<br/>adr/*.md]
    end

    subgraph "AIハブ（LLM/Agent）"
        B1[GitHub Copilot<br/>コード補完/生成]
        B2[ChatGPT<br/>対話型生成/レビュー]
        B3[Claude Code<br/>複数ファイル生成]
        B4[カスタムAgent<br/>自動生成パイプライン]
        
        C[プロンプト管理<br/>生成ルール適用]
        D[品質チェック<br/>ドキュメント参照検証]
    end

    subgraph "アウトプット（コード）"
        E1[Terraform<br/>terraform/modules/]
        E2[Lambda関数<br/>src/lambda/]
        E3[テストコード<br/>tests/]
        E4[スクリプト類<br/>scripts/]
    end

    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4
    
    B1 --> C
    B2 --> C
    B3 --> C
    B4 --> C
    
    C --> D
    D --> E1
    D --> E2
    D --> E3
    D --> E4
```

---

## 2. ドキュメントからコード生成の具体的なワークフロー

### 2.1 フェーズ別AI活用マトリックス

| フェーズ | 入力ドキュメント | AIツール | 出力コード | 確認ポイント |
|---------|----------------|----------|-----------|------------|
| インフラ基盤 | network-design.md, vpc-design.md | ChatGPT / Claude | Terraformモジュール | CIDR設計通りか |
| セキュリティ | iam-design.md, encryption.md | GitHub Copilot | IAMポリシー、KMS鍵定義 | 最小権限原則 |
| 認証認可 | authentication-flow.md | Copilot + ChatGPT | Lambda認証関数、Cognito設定 | JWT検証実装 |
| オンプレ連携 | onprem-connectivity.md | Claude Code | Direct Connect、VPN設定 | BGP設定 |
| API実装 | openapi.yaml | ChatGPT + Copilot | API Gateway、Lambda統合 | スキーマ一致 |
| テスト | test-strategy.md | Copilot | Terratest、pytest | 要件充足 |

---

## 3. 具体的な生成プロセス例

### 3.1 設計書 → Terraformコード生成

#### Step 1: 設計書の準備

```markdown
# docs/05-infrastructure/02-vpc-design.md

## VPC設計概要
- VPC CIDR: 10.0.0.0/16
- リージョン: ap-northeast-1
- 環境: prod

## サブネット設計
| 種別 | AZ | CIDR | 用途 |
|------|-----|------|------|
| public | apne1-az1 | 10.0.1.0/24 | ALB/踏み台 |
| public | apne1-az2 | 10.0.2.0/24 | ALB/踏み台 |
| private-app | apne1-az1 | 10.0.10.0/24 | ECSタスク |
| private-app | apne1-az2 | 10.0.11.0/24 | ECSタスク |
| private-db | apne1-az1 | 10.0.20.0/24 | RDS |
| private-db | apne1-az2 | 10.0.21.0/24 | RDS |

## NAT Gateway
- 各AZに配置（高可用性）
- 弹性IP: 自動割り当て
```

#### Step 2: ChatGPTプロンプト例

```
あなたはAWSインフラのエキスパートです。
以下のVPC設計書に基づいて、Terraformコードを生成してください。

【設計書】
{docs/05-infrastructure/02-vpc-design.mdの内容}

【要件】
1. Terraform v1.5以上に対応
2. モジュール構造で作成（modules/networking/）
3. 変数はvariables.tfで定義
4. 出力値（サブネットID等）をoutputs.tfで定義
5. タグ付け戦略（Environment=prod, Project=e-commerce）を含める
6. 各リソースに設計書の参照コメントを付与

【出力形式】
- main.tf
- variables.tf
- outputs.tf
- terraform.tfvars.example
```

#### Step 3: AI生成コード（一部）

```terraform
# terraform/modules/networking/main.tf
# 設計書参照: docs/05-infrastructure/02-vpc-design.md
# 要件: IRD-NET-001 VPC設計

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(var.common_tags, {
    Name = "${var.environment}-vpc"
    # 設計書: docs/05-infrastructure/02-vpc-design.md#vpc概要
    NetworkSegment = "main"
  })
}

# パブリックサブネット（AZ1）
resource "aws_subnet" "public_az1" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidrs[0]
  availability_zone       = var.availability_zones[0]
  map_public_ip_on_launch = false

  tags = merge(var.common_tags, {
    Name = "${var.environment}-public-${var.availability_zones[0]}"
    Type = "public"
    # 設計書: docs/05-infrastructure/02-vpc-design.md#サブネット設計
    LBType = "internet-facing"
  })
}

# プライベートアプリケーションサブネット（AZ1）
resource "aws_subnet" "private_app_az1" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.private_app_subnet_cidrs[0]
  availability_zone       = var.availability_zones[0]
  map_public_ip_on_launch = false

  tags = merge(var.common_tags, {
    Name = "${var.environment}-private-app-${var.availability_zones[0]}"
    Type = "private"
    # 設計書: docs/05-infrastructure/02-vpc-design.md#アプリケーション配置
    ComputeType = "ecs"
  })
}

# NAT Gateway（AZ1）
resource "aws_eip" "nat_az1" {
  domain = "vpc"
  
  tags = merge(var.common_tags, {
    Name = "${var.environment}-nat-az1"
  })
}

resource "aws_nat_gateway" "az1" {
  allocation_id = aws_eip.nat_az1.id
  subnet_id     = aws_subnet.public_az1.id

  tags = merge(var.common_tags, {
    Name = "${var.environment}-nat-az1"
    # 設計書: docs/05-infrastructure/02-vpc-design.md#nat-gateway
    HighAvailability = "true"
  })

  depends_on = [aws_internet_gateway.main]
}
```

### 3.2 API仕様 → Lambdaコード生成

#### Step 1: OpenAPI仕様

```yaml
# docs/04-api/openapi/auth-service.yaml
openapi: 3.0.1
info:
  title: 認証サービスAPI
  version: 1.0.0
paths:
  /auth/login:
    post:
      summary: ユーザーログイン
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - email
                - password
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
      responses:
        '200':
          description: ログイン成功
          content:
            application/json:
              schema:
                type: object
                properties:
                  accessToken:
                    type: string
                  refreshToken:
                    type: string
                  expiresIn:
                    type: integer
        '401':
          description: 認証失敗
        '429':
          description: レートリミット超過
      x-amazon-authorization:
        type: none  # 認証不要（ログインAPI）
```

#### Step 2: GitHub Copilot活用（VSCode上）

```python
# src/lambda/auth-handler/main.py
# GitHub Copilot: OpenAPI仕様から自動生成開始

from typing import Dict, Any
import json
import os
import boto3
from aws_lambda_powertools import Logger, Tracer, Metrics
from aws_lambda_powertools.metrics import MetricUnit
import jwt
from datetime import datetime, timedelta

logger = Logger(service="auth-handler")
tracer = Tracer(service="auth-handler")
metrics = Metrics(namespace="AuthService")

# Cognitoクライアント
cognito = boto3.client("cognito-idp")
USER_POOL_ID = os.environ["USER_POOL_ID"]
CLIENT_ID = os.environ["CLIENT_ID"]

# --- 以下、CopilotがOpenAPI仕様から生成 ---

@tracer.capture_method
def validate_login_request(body: Dict[str, Any]) -> tuple:
    """
    ログインリクエストのバリデーション
    設計書: docs/04-api/openapi/auth-service.yaml#/auth/login
    """
    if not body:
        return False, "リクエストボディが空です"
    
    email = body.get("email")
    password = body.get("password")
    
    if not email or not password:
        return False, "emailとpasswordは必須です"
    
    if not isinstance(email, str) or "@" not in email:
        return False, "無効なemail形式です"
    
    return True, None

@metrics.log_metrics
@tracer.capture_method
def handle_login(event: Dict[str, Any]) -> Dict[str, Any]:
    """
    POST /auth/login ハンドラー
    要件: IRD-AUTH-001 ユーザー認証
    設計書: docs/07-security/02-authentication-flow.md#ログインフロー
    """
    try:
        # リクエスト解析
        body = json.loads(event.get("body", "{}"))
        
        # バリデーション
        is_valid, error_msg = validate_login_request(body)
        if not is_valid:
            return {
                "statusCode": 400,
                "headers": {"Content-Type": "application/json"},
                "body": json.dumps({"error": error_msg})
            }
        
        # Cognito認証
        try:
            response = cognito.initiate_auth(
                ClientId=CLIENT_ID,
                AuthFlow="USER_PASSWORD_AUTH",
                AuthParameters={
                    "USERNAME": body["email"],
                    "PASSWORD": body["password"]
                }
            )
        except cognito.exceptions.NotAuthorizedException:
            metrics.add_metric(name="LoginFailure", unit=MetricUnit.Count, value=1)
            logger.warning(f"ログイン失敗: {body['email']}")
            return {
                "statusCode": 401,
                "headers": {"Content-Type": "application/json"},
                "body": json.dumps({"error": "メールアドレスまたはパスワードが無効です"})
            }
        
        # 成功レスポンス
        auth_result = response["AuthenticationResult"]
        metrics.add_metric(name="LoginSuccess", unit=MetricUnit.Count, value=1)
        
        return {
            "statusCode": 200,
            "headers": {
                "Content-Type": "application/json",
                "Access-Control-Allow-Origin": os.environ.get("ALLOWED_ORIGIN", "*")
            },
            "body": json.dumps({
                "accessToken": auth_result["AccessToken"],
                "refreshToken": auth_result["RefreshToken"],
                "expiresIn": auth_result["ExpiresIn"],
                "tokenType": auth_result["TokenType"]
            })
        }
        
    except Exception as e:
        logger.exception("予期せぬエラー")
        metrics.add_metric(name="LoginError", unit=MetricUnit.Count, value=1)
        return {
            "statusCode": 500,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"error": "内部サーバーエラー"})
        }
```

### 3.3 設計書 → テストコード生成

#### Step 1: テスト設計書

```markdown
# docs/10-test/03-onprem-connection-test.md

## オンプレミス接続テスト設計

### テストケース1: Direct Connectレイテンシ
- 目的: オンプレ⇔AWS間の応答時間が10ms以内であること
- 前提: Direct Connect確立済み
- 手順:
  1. オンプレ側エンドポイントにリクエスト
  2. 応答時間計測
  3. 10回実行し平均を算出

### テストケース2: VPNフェイルオーバー
- 目的: プライマリ回線障害時、30秒以内にバックアップVPNへ切替
- 前提: Direct Connect + VPN冗長構成
- 手順:
  1. Direct Connect仮想インターフェース無効化
  2. 通信復旧までの時間計測
```

#### Step 2: ChatGPTプロンプト

```
以下のテスト設計書に基づいて、Pythonの結合テストコードを生成してください。

【テスト設計書】
{docs/10-test/03-onprem-connection-test.md}

【要件】
1. pytestフレームワーク使用
2. boto3でAWSリソース操作
3. レイテンシ計測にはrequestsライブラリ使用
4. テスト結果はログに記録
5. 各テストに関連する設計書への参照コメントを付与
6. スキップ条件（例：本番環境では実行しない）を含める
```

#### Step 3: AI生成テストコード

```python
# tests/integration/test_onprem_connection.py
"""
オンプレミス接続結合テスト

設計書: docs/10-test/03-onprem-connection-test.md
要件: IRD-ONP-003 接続可用性99.9%
"""

import pytest
import boto3
import requests
import time
from datetime import datetime
import logging
import os

logger = logging.getLogger(__name__)

# テスト設定
ONPREM_ENDPOINT = os.getenv("ONPREM_ENDPOINT", "https://onprem.example.com/health")
DX_VIF_ID = os.getenv("DX_VIF_ID", "dxvif-xxxxx")
THRESHOLD_LATENCY_MS = 10  # 10ms以内
FAILOVER_THRESHOLD_SEC = 30  # 30秒以内


@pytest.mark.integration
@pytest.mark.onprem
class TestOnPremConnection:
    """
    オンプレミス接続テストクラス
    設計書: docs/10-test/03-onprem-connection-test.md
    """
    
    def setup_method(self):
        """テスト前準備"""
        self.dx_client = boto3.client("directconnect")
        self.region = boto3.session.Session().region_name
        
    def teardown_method(self):
        """テスト後処理"""
        pass
    
    @pytest.mark.skipif(
        os.getenv("ENVIRONMENT") == "prod",
        reason="本番環境では実行しない"
    )
    def test_direct_connect_latency(self):
        """
        Direct Connectレイテンシテスト
        テストケース1: docs/10-test/03-onprem-connection-test.md#テストケース1
        要件: IRD-ONP-004 レイテンシ10ms以内
        """
        latencies = []
        
        for i in range(10):
            start = datetime.now()
            
            try:
                response = requests.get(
                    ONPREM_ENDPOINT,
                    timeout=5,
                    headers={"X-Test-ID": f"latency-test-{i}"}
                )
                end = datetime.now()
                
                latency = (end - start).total_seconds() * 1000
                latencies.append(latency)
                
                logger.info(f"試行{i+1}: {latency:.2f}ms, ステータス:{response.status_code}")
                
                assert response.status_code == 200, f"HTTPステータスエラー: {response.status_code}"
                
            except requests.exceptions.RequestException as e:
                pytest.fail(f"リクエスト失敗: {e}")
        
        # 統計計算
        avg_latency = sum(latencies) / len(latencies)
        max_latency = max(latencies)
        min_latency = min(latencies)
        
        logger.info(f"レイテンシ統計 - 平均:{avg_latency:.2f}ms, 最大:{max_latency:.2f}ms, 最小:{min_latency:.2f}ms")
        
        # 結果をファイルに記録
        with open("test-results/latency.log", "a") as f:
            f.write(f"{datetime.now()}: avg={avg_latency:.2f}ms, max={max_latency:.2f}ms\n")
        
        assert avg_latency < THRESHOLD_LATENCY_MS, \
            f"平均レイテンシ{avg_latency:.2f}msが閾値{THRESHOLD_LATENCY_MS}msを超過"
    
    @pytest.mark.slow
    @pytest.mark.failover
    def test_vpn_failover(self):
        """
        VPNフェイルオーバーテスト
        テストケース2: docs/10-test/03-onprem-connection-test.md#テストケース2
        要件: IRD-ONP-005 フェイルオーバー30秒以内
        """
        # 現在の接続状態確認
        initial_check = requests.get(ONPREM_ENDPOINT, timeout=5)
        assert initial_check.status_code == 200, "初期接続確認失敗"
        
        # Direct Connect無効化（シミュレーション）
        logger.info("Direct Connect仮想インターフェース無効化開始")
        
        try:
            # 実際の無効化（テスト環境のみ）
            if os.getenv("ENVIRONMENT") == "stg":
                self.dx_client.delete_virtual_interface(
                    virtualInterfaceId=DX_VIF_ID
                )
                logger.info(f"Direct Connect無効化: {DX_VIF_ID}")
            else:
                # シミュレーションモード
                logger.info("シミュレーションモード: Direct Connect無効化想定")
            
            # フェイルオーバー時間計測
            start_time = time.time()
            recovered = False
            attempts = 0
            
            while time.time() - start_time < FAILOVER_THRESHOLD_SEC + 10:
                try:
                    response = requests.get(ONPREM_ENDPOINT, timeout=2)
                    if response.status_code == 200:
                        recovery_time = time.time() - start_time
                        recovered = True
                        break
                except:
                    pass
                
                attempts += 1
                time.sleep(1)
            
            assert recovered, f"フェイルオーバー失敗: {FAILOVER_THRESHOLD_SEC}秒以内に復旧せず"
            
            logger.info(f"フェイルオーバー完了: {recovery_time:.2f}秒, 試行回数:{attempts}")
            
            assert recovery_time < FAILOVER_THRESHOLD_SEC, \
                f"フェイルオーバー時間{recovery_time:.2f}秒が閾値{FAILOVER_THRESHOLD_SEC}秒を超過"
            
        finally:
            # Direct Connect再有効化（後片付け）
            if os.getenv("ENVIRONMENT") == "stg":
                # 実際の再有効化コード
                logger.info("Direct Connect再有効化")
                pass
```

---

## 4. AIエージェント活用パターン

### 4.1 複数ファイル一括生成（Claude Code）

```bash
# Claude Codeを使用した一括生成
$ claude-code --prompt "
以下の設計書を読み、必要なTerraformモジュールを全て生成してください。

【設計書一式】
- docs/05-infrastructure/01-aws-account-structure.md
- docs/05-infrastructure/02-vpc-design.md
- docs/05-infrastructure/03-network-connectivity.md
- docs/05-infrastructure/04-security-groups.md
- docs/05-infrastructure/05-iam-design.md

【出力先】
terraform/modules/networking/
terraform/modules/security/
terraform/modules/onprem-connect/

各モジュールは以下の構造に従うこと：
- main.tf（リソース定義）
- variables.tf（入力変数）
- outputs.tf（出力値）
- README.md（設計書参照付き）
"

# 生成結果の確認
$ ls -la terraform/modules/
```

### 4.2 GitHub Copilot Workspace活用

```yaml
# .github/copilot-workspace/onprem-module.md
## タスク: オンプレミス接続モジュール実装

### 参照ドキュメント
- docs/06-onprem-integration/01-connectivity-design.md
- docs/06-onprem-integration/02-network-requirements.md
- docs/09-adr/002-direct-connect-vs-vpn.md

### 実装計画
1. Direct Connect仮想インターフェース
2. VPN接続（バックアップ）
3. Transit Gateway設定
4. ルートテーブル伝播

### 生成指示
Copilot Workspaceに以下のコード生成を依頼：
- terraform/modules/onprem-connect/main.tf
- terraform/modules/onprem-connect/variables.tf
- terraform/environments/prod/onprem.tf
```

### 4.3 カスタムAIエージェント構築

```python
# scripts/ai-code-generator-agent.py
"""
ドキュメント駆動コード生成エージェント
設計書の変更を検出し、関連コードを自動生成/更新
"""

import os
import glob
import hashlib
import json
from pathlib import Path
import openai
import git

class DocDrivenCodeGenerator:
    """設計書からコードを生成するAIエージェント"""
    
    def __init__(self, repo_path: str):
        self.repo_path = repo_path
        self.repo = git.Repo(repo_path)
        self.openai_client = openai.OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
        
        # ドキュメントとコードのマッピング定義
        self.mapping_rules = {
            "docs/05-infrastructure/*-vpc-*.md": ["terraform/modules/networking/*.tf"],
            "docs/05-infrastructure/*-iam-*.md": ["terraform/modules/security/iam-*.tf"],
            "docs/06-onprem-integration/*.md": [
                "terraform/modules/onprem-connect/*.tf",
                "src/lambda/onprem-connector/*.py"
            ],
            "docs/07-security/*-auth*.md": [
                "terraform/modules/auth/*.tf",
                "src/lambda/auth-handler/*.py"
            ]
        }
    
    def detect_changed_docs(self) -> list:
        """変更されたドキュメントを検出"""
        changed_files = [item.a_path for item in self.repo.index.diff(None)]
        docs_changed = [f for f in changed_files if f.startswith("docs/") and f.endswith(".md")]
        return docs_changed
    
    def get_related_code_files(self, doc_path: str) -> list:
        """ドキュメントに関連するコードファイルを特定"""
        related_files = []
        for doc_pattern, code_patterns in self.mapping_rules.items():
            if Path(doc_path).match(doc_pattern):
                for code_pattern in code_patterns:
                    matched = glob.glob(os.path.join(self.repo_path, code_pattern), recursive=True)
                    related_files.extend(matched)
        return related_files
    
    def generate_code_from_doc(self, doc_path: str, target_code_path: str):
        """ドキュメントからコードを生成"""
        with open(doc_path, 'r') as f:
            doc_content = f.read()
        
        # 既存コードがある場合は読み込み
        existing_code = ""
        if os.path.exists(target_code_path):
            with open(target_code_path, 'r') as f:
                existing_code = f.read()
        
        # プロンプト構築
        prompt = f"""
        以下の設計書に基づいて、コードを生成または更新してください。
        
        【設計書】
        {doc_content}
        
        【既存コード】
        {existing_code}
        
        【要件】
        1. 設計書の内容を正確に反映すること
        2. 既存コードとの整合性を保つこと
        3. 必要なコメント（設計書参照）を追加すること
        4. Terraformのベストプラクティスに従うこと
        
        生成するコード:
        {target_code_path}
        """
        
        # AI生成
        response = self.openai_client.chat.completions.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": "あなたはAWSインフラコード生成のエキスパートです。"},
                {"role": "user", "content": prompt}
            ],
            temperature=0.3
        )
        
        generated_code = response.choices[0].message.content
        
        # コードブロック抽出（必要に応じて）
        if "```" in generated_code:
            import re
            code_blocks = re.findall(r"```(?:\w+)?\n(.*?)```", generated_code, re.DOTALL)
            generated_code = "\n".join(code_blocks)
        
        return generated_code
    
    def run(self):
        """エージェント実行"""
        changed_docs = self.detect_changed_docs()
        
        if not changed_docs:
            print("変更されたドキュメントはありません")
            return
        
        for doc_path in changed_docs:
            print(f"処理中: {doc_path}")
            related_code_files = self.get_related_code_files(doc_path)
            
            for code_file in related_code_files:
                print(f"  生成/更新: {code_file}")
                new_code = self.generate_code_from_doc(doc_path, code_file)
                
                # バックアップ作成
                if os.path.exists(code_file):
                    backup = code_file + ".bak"
                    os.rename(code_file, backup)
                
                # 新コード書き込み
                os.makedirs(os.path.dirname(code_file), exist_ok=True)
                with open(code_file, 'w') as f:
                    f.write(new_code)
                
                # Gitステージ
                self.repo.index.add([code_file])
            
            # ドキュメントのハッシュを記録（次回変更検出用）
            self.record_doc_hash(doc_path)
        
        print(f"{len(changed_docs)}件のドキュメントからコード生成完了")

# 実行
if __name__ == "__main__":
    agent = DocDrivenCodeGenerator("/path/to/repo")
    agent.run()
```

---

## 5. 品質保証と検証プロセス

### 5.1 生成コードの自動検証パイプライン

```yaml
# .github/workflows/ai-generated-code-validation.yml
name: AI Generated Code Validation

on:
  pull_request:
    paths:
      - 'terraform/**'
      - 'src/**'
      - 'docs/**'

jobs:
  validate-ai-code:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: ドキュメント参照検証
        run: |
          python scripts/check-doc-references.py \
            --code-dirs terraform,src \
            --doc-dir docs
      
      - name: Terraformコード検証
        run: |
          terraform fmt -check -recursive
          terraform validate
          checkov -d terraform/
      
      - name: Pythonコード検証
        run: |
          flake8 src/lambda/
          pylint src/lambda/
          mypy src/lambda/
      
      - name: テスト実行
        run: |
          pytest tests/ --cov=src/ --cov-report=xml
      
      - name: ドキュメントとコードの一致度レポート
        run: |
          python scripts/similarity-check.py \
            --docs docs/ \
            --code terraform/ \
            --output report.html
```

### 5.2 プロンプトテンプレート管理

```yaml
# .ai-prompts/templates/
├── terraform-module.yaml
├── lambda-function.yaml
├── iam-policy.yaml
├── test-case.yaml
└── cloudformation-template.yaml

# .ai-prompts/templates/terraform-module.yaml
name: Terraformモジュール生成
version: 1.0
description: 設計書からTerraformモジュールを生成

system_prompt: |
  あなたはAWSインフラのエキスパートであり、Terraformコード生成のスペシャリストです。
  与えられた設計書に基づいて、ベストプラクティスに従ったTerraformコードを生成してください。

user_prompt_template: |
  以下の設計書に基づいて、{module_name}モジュールのTerraformコードを生成してください。
  
  【設計書】
  {design_doc_content}
  
  【モジュール情報】
  - モジュール名: {module_name}
  - 出力先: {output_path}
  - 環境: {environment}
  
  【要件】
  1. main.tf, variables.tf, outputs.tfの3ファイルを生成
  2. 各リソースに設計書参照コメントを追加
  3. 変数には適切な型とdescriptionを設定
  4. 出力値は必要なものだけ（過剰な露出を避ける）
  5. タグ付け戦略に従う
  
  【タグ付け戦略】
  {tagging_strategy}
  
  生成コードを提供してください。
```

---

## 6. 実践的な活用シナリオ

### シナリオ1: 新機能追加（オンプレ連携機能）

```mermaid
sequenceDiagram
    participant Designer as 設計者
    participant AI as AIアシスタント
    participant Doc as ドキュメント
    participant Code as コード
    participant CI as CI/CD

    Designer->>Doc: オンプレ接続設計書更新
    Note over Designer,Doc: docs/06-onprem-integration/01-connectivity-design.md
    
    Designer->>AI: Claude Code起動
    AI->>Doc: 設計書解析
    AI->>Code: Terraformモジュール生成
    Note over AI,Code: terraform/modules/onprem-connect/
    
    Code->>CI: PR自動作成
    CI->>CI: 検証実行
    CI->>Designer: 検証結果通知
    Designer->>AI: レビュー依頼
    AI->>Code: コードレビューコメント
    Designer->>Code: 承認・マージ
```

### シナリオ2: 既存コードのドキュメント同期

```python
# scripts/sync-code-to-docs.py
"""
既存コードからドキュメントを更新/生成
（リバースエンジニアリング）
"""

def generate_doc_from_terraform(tf_file):
    """Terraformコードから設計書ドラフト生成"""
    
    # リソース抽出
    resources = parse_terraform_resources(tf_file)
    
    # AIに設計書生成依頼
    prompt = f"""
    以下のTerraformコードから、対応する設計書を生成してください。
    
    {tf_file_content}
    
    生成すべき設計書:
    - アーキテクチャ説明
    - 各リソースの選定理由
    - 変数の説明
    - 出力値の用途
    """
    
    return ai_generate(prompt)
```

---

## 7. AI活用のベストプラクティス

### 7.1 プロンプトエンジニアリングのポイント

| 要素 | 良い例 | 悪い例 |
|------|--------|--------|
| **具体性** | 「docs/05-infrastructure/02-vpc-design.mdのサブネット表に基づいて」 | 「VPC作って」 |
| **制約条件** | 「最小権限の原則に従い、IAMポリシーは必要最低限に」 | 「適当にIAM設定して」 |
| **出力形式** | 「main.tf, variables.tf, outputs.tfの3ファイルを生成」 | 「コードください」 |
| **参照明示** | 「各リソースに # 設計書参照: ... のコメントを追加」 | 「コメント適宜」 |

### 7.2 レビューポイント

```markdown
# AI生成コードレビューチェックリスト

## ドキュメント一致性
- [ ] 設計書のCIDR/IPアドレスが正確に反映されているか
- [ ] 非機能要件（可用性、性能）がコードに反映されているか
- [ ] ADRで決定した内容と矛盾していないか

## コード品質
- [ ] 変数名・リソース名が命名規則に従っているか
- [ ] ハードコードされた値がないか（variables.tfで定義）
- [ ] セキュリティグループが最小権限になっているか

## 設計思想の継承
- [ ] 設計書の「なぜそうしたか」がコードに現れているか
- [ ] コメントに設計書参照が含まれているか
```

### 7.3 反復改善サイクル

```mermaid
graph LR
    A[設計書更新] --> B[AIコード生成]
    B --> C[自動検証]
    C --> D{問題あり？}
    D -->|Yes| E[プロンプト改善]
    E --> B
    D -->|No| F[レビュー]
    F --> G{修正必要？}
    G -->|Yes| H[設計書修正]
    H --> A
    G -->|No| I[マージ]
```

---

## 8. まとめ：AIハブ活用の成功要因

### 8.1 成功の鍵
1. **ドキュメントの構造化**：AIが理解しやすい形式（Markdown + YAML frontmatter）
2. **プロンプトテンプレートの標準化**：再利用可能なテンプレート集
3. **フィードバックループの確立**：生成コードの品質評価と改善
4. **トレーサビリティの確保**：コード ↔ 設計書の双方向参照
5. **段階的適用**：単純なモジュールから複雑な連携機能へ

### 8.2 期待される効果
- **開発速度**: 2-3倍高速化（単純なコード生成）
- **品質**: 設計書との一致度向上（乖離防止）
- **保守性**: 設計意図の明確な継承
- **オンボーディング**: 新メンバーの理解促進

AIハブを活用することで、**「ドキュメントを書けばコードが生まれる」** 状態を実現し、DocDDの本来の価値を最大限に引き出すことができます。

---
