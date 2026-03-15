flowchart TB
    subgraph Users["Users & clients"]
        EndUser["End user (browser)"]
        PartnerSys["Partner systems (e.g. HR, portals)"]
    end

    subgraph BPRU["BPRU system"]
        subgraph WebApp["Next.js web app (single deployable)"]
            Pages["Pages (registration, success)"]
            TRPC["tRPC API (/api/trpc)"]
            NextAuth["NextAuth (/api/auth)"]
            Health["Health (/api/health)"]
            Producers["SQS producers\n(registration retry, tier update, invalidation)"]
            Consumers["SQS consumers (in-process)\n• Registration retry\n• Tier update\n• Invalidation\n• Invalidation cron\n• User eligibility (file upload)"]
        end

        subgraph ExtAPI["External APIs (Express, separate deployable)"]
            Deregister["PATCH /deregister"]
            Barcode["GET /barcode/:userId"]
            TierUpdate["PATCH /tier-update"]
        end

        subgraph Lambdas["AWS Lambda"]
            GatewayAuth["gateway-authorizer"]
            Migration["bpme-registration-migration"]
        end

        subgraph Data["Data stores"]
            DynamoDB["DynamoDB\n(per-partner tables)"]
            SQS["SQS queues\n• Registration processing\n• Tier update\n• Invalidation\n• Invalidation cron\n• User eligibility (file upload)"]
            S3["S3\n(eligibility file uploads)"]
        end
    end

    subgraph External["External systems"]
        CIP["CIP (BP identity / OIDC)"]
        Comarch["Comarch (loyalty / barcode)"]
        Salesforce["Salesforce (consent, contact)"]
        Cassie["Cassie (consent)"]
        PartnerAPIs["Partner APIs\n(Qantas, AGL, Carsales, etc.)\n(eligibility, notification)"]
    end

    EndUser --> Pages
    EndUser --> NextAuth
    Pages --> TRPC
    TRPC --> Producers
    Producers --> SQS
    SQS --> Consumers
    Consumers --> DynamoDB
    TRPC --> DynamoDB
    NextAuth --> CIP

    PartnerSys --> ExtAPI
    PartnerSys --> S3
    ExtAPI --> DynamoDB
    GatewayAuth -.-> ExtAPI

    Consumers --> DynamoDB
    Consumers --> Comarch
    Consumers --> Salesforce
    Consumers --> Cassie
    Consumers --> PartnerAPIs
    TRPC --> Comarch
    TRPC --> Salesforce
    TRPC --> Cassie
    TRPC --> PartnerAPIs
    UserEligibility["User eligibility consumer"] --> S3
    Consumers --> UserEligibility
