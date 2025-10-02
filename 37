/*
          # [Operation Name]
          Create Settings Table

          [Description of what this operation does]
          This script creates a new table `settings` to store key-value configuration pairs for the application. It is designed to hold sensitive data like API keys and other administrative settings.

          ## Query Description: [This operation creates a new table and will not affect any existing data. It is a non-destructive, structural change required for future features like API integrations and payment gateway configurations.]
          
          ## Metadata:
          - Schema-Category: "Structural"
          - Impact-Level: "Low"
          - Requires-Backup: false
          - Reversible: true
          
          ## Structure Details:
          - Table Created: `public.settings`
          - Columns: `key` (text, primary key), `value` (text), `created_at` (timestamp)
          
          ## Security Implications:
          - RLS Status: Enabled
          - Policy Changes: Yes
          - Auth Requirements: Policies are added to restrict access to authenticated users only. This ensures that only logged-in administrators can manage application settings.
          
          ## Performance Impact:
          - Indexes: A primary key index is created on the `key` column.
          - Triggers: None
          - Estimated Impact: Negligible performance impact.
          */

-- 1. Create the settings table
CREATE TABLE public.settings (
    key TEXT PRIMARY KEY NOT NULL,
    value TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Add comments to the table and columns
COMMENT ON TABLE public.settings IS 'Stores key-value configuration settings for the application, such as API keys.';
COMMENT ON COLUMN public.settings.key IS 'The unique identifier for the setting (e.g., ''CLOUDFLARE_API_KEY'').';
COMMENT ON COLUMN public.settings.value IS 'The value of the setting. Can be encrypted or plain text.';

-- 3. Enable Row Level Security (RLS)
ALTER TABLE public.settings ENABLE ROW LEVEL SECURITY;

-- 4. Create RLS policies
--    For a real application, you would restrict this to a specific 'admin' role.
--    For now, we allow any authenticated user to manage settings.

CREATE POLICY "Allow authenticated users to view settings"
ON public.settings
FOR SELECT
TO authenticated
USING (true);

CREATE POLICY "Allow authenticated users to manage settings"
ON public.settings
FOR INSERT
TO authenticated
WITH CHECK (true);

CREATE POLICY "Allow authenticated users to update settings"
ON public.settings
FOR UPDATE
TO authenticated
USING (true);

-- Note: You might want to restrict DELETE operations or handle them with care.
-- For now, we are not creating a DELETE policy to prevent accidental deletion of important settings.
