/*
          # [Full SaaS Schema]
          This migration creates all the necessary tables for the advanced features of the SaaS platform, including roles, logs, alerts, and a full support/documentation system.

          ## Query Description: This operation is structural and adds new tables and columns without deleting existing data. It will:
          1. Add a `role` column to the `profiles` table to distinguish between 'admin' and 'client' users.
          2. Create tables for `logs`, `alerts`, `documentation_articles`, `support_tickets`, and `ticket_messages`.
          3. Enable Row Level Security (RLS) on all new tables to ensure data privacy and security.
          4. Set up foreign key relationships between tables (e.g., logs to domains, tickets to users).
          This is a safe operation as it only adds new structures.

          ## Metadata:
          - Schema-Category: "Structural"
          - Impact-Level: "Low"
          - Requires-Backup: false
          - Reversible: true (by dropping the new tables and column)

          ## Structure Details:
          - **Altered Tables:** `profiles`
          - **New Tables:** `logs`, `alerts`, `documentation_articles`, `support_tickets`, `ticket_messages`
          - **New Types:** `user_role`, `alert_type`, `alert_severity`, `ticket_status`, `ticket_priority`

          ## Security Implications:
          - RLS Status: Enabled on all new tables.
          - Policy Changes: Yes, new policies are created for all new tables to enforce user-level access control.
          - Auth Requirements: Policies are based on `auth.uid()`.

          ## Performance Impact:
          - Indexes: Indexes are added on foreign key columns (`user_id`, `domain_id`, `ticket_id`) to optimize query performance.
          - Triggers: No new triggers are added in this migration.
          - Estimated Impact: Low performance impact on existing operations. Will improve performance for future queries on new tables.
          */

-- Create custom ENUM types for better data integrity
CREATE TYPE public.user_role AS ENUM ('admin', 'client');
CREATE TYPE public.alert_type AS ENUM ('attack', 'downtime', 'quota', 'performance');
CREATE TYPE public.alert_severity AS ENUM ('low', 'medium', 'high', 'critical');
CREATE TYPE public.ticket_status AS ENUM ('open', 'in_progress', 'closed');
CREATE TYPE public.ticket_priority AS ENUM ('low', 'medium', 'high');

-- Add role column to profiles table
ALTER TABLE public.profiles
ADD COLUMN role public.user_role NOT NULL DEFAULT 'client';

-- Create Logs table
CREATE TABLE public.logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    domain_id UUID REFERENCES public.domains(id) ON DELETE CASCADE,
    type TEXT NOT NULL,
    ip_address INET,
    country_code CHAR(2),
    user_agent TEXT,
    details JSONB
);
ALTER TABLE public.logs ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can view their own logs" ON public.logs
FOR SELECT USING (auth.uid() = user_id);
CREATE INDEX ON public.logs(user_id);
CREATE INDEX ON public.logs(domain_id);
CREATE INDEX ON public.logs(type);


-- Create Alerts table
CREATE TABLE public.alerts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    domain_id UUID REFERENCES public.domains(id) ON DELETE SET NULL,
    type public.alert_type NOT NULL,
    severity public.alert_severity NOT NULL,
    description TEXT NOT NULL,
    is_read BOOLEAN NOT NULL DEFAULT false
);
ALTER TABLE public.alerts ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can manage their own alerts" ON public.alerts
FOR ALL USING (auth.uid() = user_id);
CREATE INDEX ON public.alerts(user_id);
CREATE INDEX ON public.alerts(is_read);


-- Create Documentation Articles table
CREATE TABLE public.documentation_articles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    title TEXT NOT NULL,
    slug TEXT NOT NULL UNIQUE,
    content TEXT,
    category TEXT
);
ALTER TABLE public.documentation_articles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "All users can read documentation" ON public.documentation_articles
FOR SELECT USING (true);
CREATE POLICY "Admins can manage documentation" ON public.documentation_articles
FOR ALL USING (
  (SELECT role FROM public.profiles WHERE id = auth.uid()) = 'admin'
);


-- Create Support Tickets table
CREATE TABLE public.support_tickets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    subject TEXT NOT NULL,
    status public.ticket_status NOT NULL DEFAULT 'open',
    priority public.ticket_priority NOT NULL DEFAULT 'medium'
);
ALTER TABLE public.support_tickets ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can manage their own tickets" ON public.support_tickets
FOR ALL USING (auth.uid() = user_id);
CREATE POLICY "Admins can view all tickets" ON public.support_tickets
FOR SELECT USING (
  (SELECT role FROM public.profiles WHERE id = auth.uid()) = 'admin'
);
CREATE INDEX ON public.support_tickets(user_id);
CREATE INDEX ON public.support_tickets(status);


-- Create Ticket Messages table
CREATE TABLE public.ticket_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    ticket_id UUID NOT NULL REFERENCES public.support_tickets(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    content TEXT
);
ALTER TABLE public.ticket_messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can manage messages in their own tickets" ON public.ticket_messages
FOR ALL USING (
  ticket_id IN (SELECT id FROM public.support_tickets WHERE user_id = auth.uid())
);
CREATE POLICY "Admins can manage all messages" ON public.ticket_messages
FOR ALL USING (
  (SELECT role FROM public.profiles WHERE id = auth.uid()) = 'admin'
);
CREATE INDEX ON public.ticket_messages(ticket_id);
CREATE INDEX ON public.ticket_messages(user_id);

-- Set the first user as admin (run this manually if needed, or handle in app logic)
-- UPDATE public.profiles SET role = 'admin' WHERE created_at = (SELECT MIN(created_at) FROM public.profiles);
