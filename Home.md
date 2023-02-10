Dette er en node-red baseret exporter til is2iot. 

Den kan trække gateways og devices ud og skrive dem til et par tabeller i postgres

Installation og konfiguration består i grove træk af følgende:
- database setup
- OS2iot setup
- node-red setup

# Database
Opret tabeller som vist herunder. Opret en rolle der kan skrive til tabellerne.

       CREATE TABLE public.gateways (
            id varchar NOT NULL,
            "name" varchar NULL,
            description varchar NULL,
            lat float8 NULL,
            lon float8 NULL,
            altitude numeric NULL,
            last_seen_at timestamptz NULL,
            "owner" varchar NOT NULL,
            updated timestamptz NULL,
            CONSTRAINT gateways_pk PRIMARY KEY (id, owner)
        );
        CREATE INDEX gateways_owner_idx ON public.gateways USING btree (owner);

        CREATE TABLE public.devices (
            "name" varchar NULL,
            lat float8 NULL,
            lon float8 NULL,
            comment_on_location varchar NULL,
            "comment" varchar NULL,
            metadata jsonb NULL,
            device_eui varchar NULL,
            id varchar NOT NULL,
            sent_time timestamptz NULL,
            app_id int4 NOT NULL DEFAULT '-1'::integer,
            device_status_battery float4 NULL,
            "owner" varchar NOT NULL,
            updated timestamptz NULL,
            CONSTRAINT devices_pk PRIMARY KEY (id, owner)
        );
        CREATE INDEX devices_app_id_idx ON public.devices USING btree (app_id);
        CREATE INDEX devices_owner_idx ON public.devices USING btree (owner);

# OS2iot

opret API nøgler til de organisationer der skal eksporteres udstyr fra. Nøglerne behøver kun læseadgang. En API nøgle ligner et uuid. fx `38af78ce-5079-4bca-9e0d-8b03398db740`

# node-red
Importer 
